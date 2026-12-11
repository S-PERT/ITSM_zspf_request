## Application Details
|               |
| ------------- |
|**Generation Date and Time**<br>Wed Sep 23 2026 12:34:22 GMT+0900 (Korean Standard Time)|
|**App Generator**<br>SAP Fiori Application Generator|
|**App Generator Version**<br>1.32.0|
|**Generation Platform**<br>Visual Studio Code|
|**Template Used**<br>List Report Page V4|
|**Service Type**<br>OData URL|
|**Service URL**<br>https://saphana2.s-pert.com:44360/sap/opu/odata4/sap/zsp_itsm_p_request_ui_v4/srvd/sap/zsp_itsm_p_request_ui/0001/|
|**Module Name**<br>zspf_request|
|**Application Title**<br>고객업체 요청관리|
|**Namespace**<br>zsp.itsm|
|**UI5 Theme**<br>sap_horizon|
|**UI5 Version**<br>1.152.0|
|**Enable TypeScript**<br>False|
|**Add Eslint configuration**<br>True, see https://www.npmjs.com/package/@sap-ux/eslint-plugin-fiori-tools#rules for the eslint rules.|
|**Main Entity**<br>Main|
|**Navigation Entity**<br>None|

## zspf_request

고객업체 요청관리

### Starting the generated app

-   This app has been generated using the SAP Fiori tools - App Generator, as part of the SAP Fiori tools suite.  To launch the generated application, run the following from the generated application root folder:

```
    npm start
```

- It is also possible to run the application using mock data that reflects the OData Service URL supplied during application generation.  In order to run the application with Mock Data, run the following from the generated app root folder:

```
    npm run start-mock
```

#### Pre-requisites:

1. Active NodeJS LTS (Long Term Support) version and associated supported NPM version.  (See https://nodejs.org)


### Custom Extensions & Enhancements

Fiori Elements 표준 List Report / Object Page V4 템플릿에 적용된 커스텀 확장(Rich Text Editor, 댓글 피드, Side Effects, Cross-App Navigation 필터링 제어, 진행/완료/전체 탭, 커스텀 필터, 필드 도움말 등) 내역입니다.

<br>

#### 1) manifest.json — 커스텀 섹션 등록 (에디터 & 댓글)

`sap.ui5 > routing > targets > MainObjectPage > options > settings > content > body > sections` 아래에 커스텀 섹션 3개(요청내역, 처리내역, 댓글)를 선언하여 ObjectPage에 마운트합니다.

```json
"MainObjectPage": {
  "options": {
    "settings": {
      "editableHeaderContent": false,
      "contextPath": "/Main",
      "controllerExtensions": {
        "sap.fe.templates.ObjectPage.ObjectPageController": {
          "controllerName": "zsp.itsm.zspfrequest.ext.controller.ObjectPageExt"
        }
      },
      "content": {
        "body": {
          "sections": {
            "ReqComent": {
              "template": "zsp.itsm.zspfrequest.ext.fragment.ReqComent",
              "position": {
                "placement": "After",
                "anchor": "ItemAttachment"
              },
              "title": "요청내역"
            },
            "ProComent": {
              "template": "zsp.itsm.zspfrequest.ext.fragment.ProComent",
              "position": {
                "placement": "After",
                "anchor": "ReqComent"
              },
              "title": "처리내역"
            },
            "ReqFeed": {
              "template": "zsp.itsm.zspfrequest.ext.fragment.FeedNote",
              "position": {
                "placement": "After",
                "anchor": "ProComent"
              },
              "title": "댓글"
            }
          }
        }
      }
    }
  }
}
```

#### 2) ReqComent.fragment.xml / ProComent.fragment.xml — Rich Text Editor UI 구성
표준 화면에 삽입될 커스텀 에디터 영역입니다. TinyMCE 대신 `TiptapEditor` 커스텀 UI5 컨트롤을 사용하여 OData V4 모델과 양방향(TwoWay) 데이터 바인딩을 수행합니다.

```xml
<core:FragmentDefinition
    xmlns="sap.m"
    xmlns:core="sap.ui.core"
    xmlns:editor="zsp.itsm.zspfrequest.ext.controller"> 
    
    <VBox class="sapUiContentPadding">
        <editor:TiptapEditor
            id="myTE"
            value="{path: 'ReqComent', mode: 'TwoWay'}" 
            editable="{ui>/isEditable}" />
    </VBox>
</core:FragmentDefinition>
```

#### 3) TiptapEditor.js — 에디터 커스텀 컨트롤 정의
`sap/ui/core/Control`을 확장하여 Tiptap 런타임을 감싸는 커스텀 UI5 컨트롤 래퍼를 생성합니다. `onAfterRendering`에서 Tiptap 인스턴스를 마운트하고, 변경 시 `setProperty`를 통해 OData 모델에 동기화합니다.

```javascript
sap.ui.define([
    "sap/ui/core/Control",
    "zsp/itsm/zspfrequest/ext/controller/tiptap"
], function (Control, Runtime) {
    "use strict";
    return Control.extend("zsp.itsm.zspfrequest.ext.controller.TiptapEditor", {
        // ... (properties: value, editable)
        onAfterRendering: function () {
            this._runtime = Runtime.mount(this.getDomRef("host"), {
                value: this.getValue(),
                editable: this.getEditable(),
                onChange: function (html) {
                    this.setProperty("value", html, true);
                }.bind(this)
            });
        }
        // ...
    });
});
```

#### 4) FeedNote.fragment.xml & FeedNote.js — 댓글(ReqFeed) 피드 및 멘션 링크
ObjectPage 내 댓글 섹션으로, OData V4 Composition 자식 엔티티 `_ReqFeed`와 연동되는 소통 피드 컴포넌트입니다.

* **화면 구성 (`FeedNote.fragment.xml`)**:
  - `sap.m.FeedInput`: 수정 모드(`{ui>/isEditable}`)에 따라 활성화/비활성화 제어.
  - `sap.m.List` & `sap.m.FeedListItem`: 최신순(`FeedNum` 내림차순) 정렬, 등록자, 등록일시, 본문 바인딩 및 삭제 액션(`FeedListItemAction`) 제공.
* **로직 및 멘션 링크 (`FeedNote.js` & `ObjectPageExt.controller.js`)**:
  - `onPostFeed`: OData V4 바인딩의 `create` 메서드를 통해 초안(Draft) 상태로 댓글 생성.
  - `onDeleteFeed`: `MessageBox.confirm` 확인 후 선택된 댓글 컨텍스트의 `delete()` 실행.
  - **스마트 멘션 기능**: 본문 내 `@홍길동` 및 `#홍길동(변경권한추가)` 패턴을 감지하여 운영담당자 앱(`ZSPF_OPERMANAGER-display`)으로 이동하는 Semantic FLP 링크(`<a>` 태그)로 자동 변환.
* **스타일 처리 (`editor.css`)**:
  - 조회(Disabled) 모드에서도 아바타가 흐려지지 않고 명확하게 유지되며, 안내 문구가 스타일링된 상태로 입력이 방지되도록 CSS 확장 적용.

```javascript
// FeedNote.js — 멘션 변환 예시
function _processMentions(sText) {
    // #홍길동 or #홍길동(변경권한추가) -> 담당자 앱 URL 생성
    sResult = sResult.replace(/#([a-zA-Z0-9가-힣_-]+)(?:\(변경권한추가\))?/g, function (match, sName) {
        var sUrl = _buildUrl(sName);
        return '<a href="' + sUrl + '">#' + sName + '(변경권한추가)</a>';
    });
    // @홍길동 -> 담당자 앱 URL 생성
    sResult = sResult.replace(/@([a-zA-Z0-9가-힣_-]+)/g, function (match, sName) {
        var sUrl = _buildUrl(sName);
        return '<a href="' + sUrl + '">@' + sName + '</a>';
    });
    return sResult;
}
```

#### 5) Selection Fields 및 Side Effects 구성

* **진행담당자(ProManager) 헤더 중복 해결 및 Navigation Path 필터링 (`_Promanager/Manager`)**:
  - 헤더 FilterBar 조회를 위해 `ZSP_ITSM_R_REQUEST`에 1:N 자식 테이블(`zsp_itsm_0041`)을 직접 조인했던 결함으로 인해 동일한 요청이 여러 행으로 중복 출력되던 문제를 해결했습니다.
  - CTS `SPDK903932`를 통해 CDS 루트 뷰(`ZSP_ITSM_R_REQUEST`), 프로젝션 뷰(`zsp_itsm_p_request`), MDE에서 잘못 투영되었던 `ProManager` 필드 및 `_ProgMng` 조인을 완전히 제거하여 루트 엔티티의 1건당 1행 유일성을 정상 복원했습니다.
  - Fiori Elements 상단 FilterBar에서의 진행담당자 검색은 `zspf_custmaster`와 동일한 정석 방식으로, 로컬 어노테이션(`annotation.xml`)의 `UI.SelectionFields`에 자식 엔티티 내비게이션 경로인 `<PropertyPath>_Promanager/Manager</PropertyPath>`를 정의하여 데이터 복제 없이 담당자별 필터 조회가 정상 동작하도록 최적화했습니다.

* **Side Effects (필드 변경 즉각 동기화)**:
  - RAP 백엔드의 Determination 로직(`setDefault`, `setManHours`)에 맞춰 사용자가 값을 변경하는 즉시 UI 필드가 재계산/동기화되도록 OData V4 Side Effects를 구성했습니다.
    - `CustnoChange`: 고객업체코드(`Custno`) 입력 시 고객명, 고객담당자, 기본 요청일/시작일/완료예정일, 기본 난이도/우선순위, 공수시간, 솔루션 구분(초기화 및 입력 가능 여부)과 고객담당자 연락처 카드(`_PersnoContact`) 동시 갱신 (상세: 19번 항목).
    - `PersnoChange`: 고객담당자(`Persno`) 변경 시 담당자명과 연락처 카드 갱신.
    - `ReqTypeChange`: 요청유형(`ReqType`) 변경 시 유형 텍스트 및 기준 공수시간(`ManHours`) 갱신.
    - `ZlevelChange`: 난이도(`Zlevel`) 변경 시 난이도 텍스트, 기준 공수시간(`ManHours`), 완료예정일(`PlanDate`) 갱신.
    - `StartDateChange`: 시작일(`StartDate`) 변경 시 완료예정일(`PlanDate`) 갱신.
    - `AttachmentChange`: 첨부파일 추가/삭제 시 첨부파일 테이블 상태 갱신.

```xml
<Annotation Term="Common.SideEffects" Qualifier="CustnoChange">
    <Record Type="Common.SideEffectsType">
        <PropertyValue Property="SourceProperties">
            <Collection>
                <PropertyPath>Custno</PropertyPath>
            </Collection>
        </PropertyValue>
        <PropertyValue Property="TargetProperties">
            <Collection>
                <PropertyPath>Custname</PropertyPath>
                <PropertyPath>Persno</PropertyPath>
                <PropertyPath>Persname</PropertyPath>
                <PropertyPath>ReqDate</PropertyPath>
                <PropertyPath>Zlevel</PropertyPath>
                <PropertyPath>LevelText</PropertyPath>
                <PropertyPath>Ranks</PropertyPath>
                <PropertyPath>RankText</PropertyPath>
                <PropertyPath>ManHours</PropertyPath>
            </Collection>
        </PropertyValue>
    </Record>
</Annotation>
```

#### 6) Cross-App Navigation 필터 정리 및 감사 필드 제한

고객마스터(`zspf_custmaster`) 등 외부 앱에서 Cross-App Navigation(의도된 `Custno` 전달)을 통해 본 앱의 ListReport로 진입할 때, 원치 않는 필터(예: `CreatedBy`, `CreatedAt` 등 공통 감사 필드)가 FilterBar에 유입되어 검색 조건이 왜곡되는 현상을 방지하도록 다계층 보호 로직을 구현했습니다.

* **manifest.json (Inbound 파라미터 제약)**:
  - 인바운드 네비게이션 시 `Custno`만 선택적 허용하고, 기타 미정의 파라미터는 무시(`additionalParameters: "ignored"`)하도록 선언.
  - `ListReportController` 확장을 등록:
  ```json
  "sap.ui5": {
    "extends": {
      "extensions": {
        "sap.ui.controllerExtensions": {
          "sap.fe.templates.ListReport.ListReportController": {
            "controllerName": "zsp.itsm.zspfrequest.ext.controller.ListReportExt"
          }
        }
      }
    }
  }
  ```
* **Component.js (초기 파라미터 필터링)**:
  - `init` 생명주기에서 `oComponentData.startupParameters`를 가로채어 감사 필드(`CreatedBy`, `CreatedAt`, `LastChangedBy` 등)를 선제 삭제.
* **ListReportExt.controller.js (동적 외부 상태 정제)**:
  - `sap-xapp-state` 진입 시 `sap/ui/mdc/p13n/StateUtil`을 사용하여 FilterBar의 상태를 조회한 뒤, 화이트리스트(`Custno`, 진행 담당자명 커스텀 필터 `CustomFilterProMngName`, FE 내부 `$editState` 등 `$` 접두어 키)에 속하지 않는 필터 조건을 `filtered: false, visible: false`로 동적 제거(Delta 처리)하고 자동 검색(`triggerSearch`)을 수행.

#### 7) 완료일변경 (changeRealDate) 액션 인스턴스 기본값 바인딩

* **기존 완료일 자동 세팅**:
  - `changeRealDate` 팝업 파라미터 엔티티 `ZSP_ITSM_A_REALDATE`에 `@UI.defaultValue: #( 'ELEMENT_OF_REFERENCED_ENTITY: RealDate' )` 어노테이션을 부여하여, Fiori Elements 표준 다이얼로그가 열릴 때 해당 행의 기존 완료일(`RealDate`)이 기본값으로 자동 바인딩되도록 구성했습니다.
  - 인스턴스 Feature Control을 통해 진행상태가 완료(`'S'`)인 건에 대해서만 액션 버튼이 활성화됩니다.

#### 8) 진행담당자(_Promanager/Manager) 필터바 설정 및 헤더 중복 방지

* **헤더 데이터 중복(Duplicate Rows) 원천 차단**:
  - 1:N 관계인 진행담당자(`zsp_itsm_0041`)를 루트 CDS 뷰(`ZSP_ITSM_R_REQUEST`)에 직접 조인하여 헤더 필드로 노출하던 이전 방식은 담당자가 복수인 요청 건에서 헤더 레코드가 N개로 증식되는 문제가 있었습니다.
  - 헤더 뷰의 1:N 직접 조인 필드를 제거하고, 순수 Composition 네비게이션(`_Promanager`)으로만 관계를 유지하도록 백엔드(CTS: `SPDK903932`)를 정비했습니다.
* **UI5 FilterBar 네비게이션 필터 구성**:
  - `annotation.xml`: `UI.SelectionFields` 컬렉션에 `<PropertyPath>_Promanager/Manager</PropertyPath>`를 정의하여 네비게이션 필터링 지원.
  - `manifest.json`: `MainList`의 `controlConfiguration`에 `@com.sap.vocabularies.UI.v1.SelectionFields` 설정을 추가하고, `_Promanager/Manager`의 `availability`를 `"Default"`로 지정하여 별도 Adapt Filters 조작 없이도 필터바에 즉시 노출되도록 구성.
* **OData V4 Lambda 필터링 동작**:
  - UI5 필터바에서 진행담당자를 지정하면 OData V4 `$filter=_Promanager/any(d:d/Manager eq '...')` 요청이 발생하며, SAP Gateway/RAP 엔진이 이를 `EXISTS` 서브쿼리로 처리하므로 헤더 건수의 왜곡 및 중복 행 없이 해당 담당자가 포함된 요청만 정확하게 조회됩니다.

<br>

#### 9) CustnoCell (커스텀 컬럼 Fragment) — 고객업체명 및 고객마스터 바로가기

요청 목록에서 고객사명과 코드를 시각적으로 일목요연하게 표시하기 위해 커스텀 XML Fragment 기반의 테이블 컬럼을 구성했습니다.

* **manifest.json (커스텀 컬럼 등록)**:
  `controlConfiguration > @com.sap.vocabularies.UI.v1.LineItem > columns`에 `CustnoCell`을 선언했습니다.
```json
"columns": {
  "CustnoCell": {
    "header": "고객업체",
    "width": "13rem",
    "horizontalAlign": "Begin",
    "position": {
      "anchor": "DataField::ReqType",
      "placement": "Before"
    },
    "template": "zsp.itsm.zspfrequest.ext.fragment.CustnoCell",
    "properties": [
      "Custno",
      "Custname"
    ]
  }
}
```

* **CustnoCell.fragment.xml (UI 정의)**:
  고객업체명(`Custname` 또는 `Custno`) 텍스트와 고객마스터 앱(`ZSPF_CUSTMASTER`)으로 이동하는 버튼을 HBox로 배치합니다. 버튼은 텍스트 없이 아이콘(`sap-icon://customer`)과 툴팁만 표시하며, 이에 맞춰 컬럼 폭을 `18rem` → `13rem`으로 줄였습니다.
```xml
<HBox alignItems="Center">
    <Text
        text="{= ${Custname} || ${Custno} }"
        wrapping="false"
        class="sapUiTinyMarginEnd" />
    <Button
        icon="sap-icon://customer"
        type="Transparent"
        tooltip="고객업체(ZSPF_CUSTMASTER) 바로가기"
        press="handler.onNavigateToCustmaster"
        core:require="{ handler: 'zsp/itsm/zspfrequest/ext/controller/CustnoCellHandler' }" />
</HBox>
```

<br>

#### 10) ListReportExt.controller.js — GridTable 라인(행) 클릭 시 Object Page 자동 진입 네비게이션

요청 목록의 수많은 컬럼을 원활하게 열람할 수 있도록 하단 가로 스크롤바와 컬럼 폭 고정을 제공하는 `GridTable` 설정을 유지하면서, 목록의 **행(라인)이나 셀을 클릭했을 때 바로 요청 상세(Object Page)로 진입**할 수 있도록 컨트롤러 확장 이벤트를 구현했습니다.

* **작동 원리 및 세부 제어**:
  - `ListReportExt.controller.js`의 `onAfterRendering` 생명주기에서 `sap.ui.mdc.Table` 초기화(`initialized()`) 시 내부 `sap.ui.table.Table` 인스턴스에 `cellClick` 리스너를 등록합니다.
  - **체크박스 열 제외**: 행 삭제/일괄 처리를 위해 좌측 체크박스 열(`columnIndex < 0`)을 누를 때는 상세 페이지로 이동하지 않고 순수 체크박스 선택만 유지되도록 보호했습니다.
  - **내부 액션 버튼 보호**: 셀 안의 고객업체 바로가기 버튼이나 링크(`.sapMBtn`, `.sapMLnk` 등)를 누를 때는 해당 버튼 고유의 기능만 실행되고 상세 페이지로 이동하지 않도록 이벤트 타겟 필터링을 적용했습니다.
  - 셀 클릭 시 해당 행의 `rowBindingContext`를 추출하여 Fiori Elements 표준 `routing.navigate(oContext)`를 호출합니다.

```javascript
// ListReportExt.controller.js — GridTable 행 클릭 네비게이션 연동
function attachGridRowNavigation(oController) {
    var oView = oController.base.getView();
    var oExtensionAPI = oController.base.getExtensionAPI();
    if (!oView || !oExtensionAPI || !oExtensionAPI.routing) return;

    function doAttach(oInnerTable) {
        if (!oInnerTable || oInnerTable._bRowNavAttached) return;
        oInnerTable._bRowNavAttached = true;

        oInnerTable.attachCellClick(function (oEvent) {
            var iColIndex = oEvent.getParameter("columnIndex");
            if (iColIndex === undefined || iColIndex === null || iColIndex < 0) return; // 체크박스 제외

            var oDomEvent = window.event;
            var oTarget = (oDomEvent && oDomEvent.target) || null;
            if (oTarget && (oTarget.closest("button") || oTarget.closest(".sapMBtn") || oTarget.closest(".sapMLnk"))) return;

            var oContext = oEvent.getParameter("rowBindingContext");
            if (oContext) {
                oExtensionAPI.routing.navigate(oContext);
            }
        });
    }

    var aTables = oView.findAggregatedObjects(true, function (o) { return o && o.isA && o.isA("sap.ui.table.Table"); });
    if (aTables && aTables.length) aTables.forEach(doAttach);

    var aMdcTables = oView.findAggregatedObjects(true, function (o) { return o && o.isA && o.isA("sap.ui.mdc.Table"); });
    if (aMdcTables && aMdcTables.length) {
        aMdcTables.forEach(function (oMdc) {
            if (oMdc.initialized) {
                oMdc.initialized().then(function () {
                    var oInner = oMdc.getAggregation("_content") || (typeof oMdc._getTable === "function" && oMdc._getTable());
                    if (oInner && oInner.isA && oInner.isA("sap.ui.table.Table")) doAttach(oInner);
                });
            }
        });
    }
}
```

<br>

#### 11) annotation.xml — reqDelete 및 proMngDelete(논리 삭제) 액션 실행 시 테이블 자동 새로고침(Common.SideEffects)

BDEF의 `reqDelete`(요청사항 삭제) 및 `proMngDelete`(처리담당자 삭제) 액션은 레코드를 물리적으로 삭제하지 않고 `delflag = 'X'`로 처리하는 논리적 삭제(Soft Delete) 방식으로 동작합니다. OData V4 Fiori Elements 환경에서 커스텀 액션(POST) 실행 후 테이블 캐시가 자동 갱신되지 않아 화면에 삭제된 행이 유지되던 현상을 해결하기 위해 SideEffects 어노테이션을 적용했습니다.

* **현상 및 원인**:
  - `reqDelete` / `proMngDelete` 액션 수행 시 백엔드 CDS View(`where delflag is initial`)에서 해당 데이터가 제외되지만, 프론트엔드에서는 엔티티셋 재조회 트리거가 없어 브라우저를 새로고침하기 전까지 행이 유지됨.
* **해결 방안 (`annotation.xml`)**:
  - `SAP__self.MainType` 대상에 `reqDelete` 실행 시 루트 엔티티셋(`/com.sap.gateway.srvd.zsp_itsm_p_request_ui.v0001.Container/Main`)을 재조회하는 `Common.SideEffects` 정의.
  - `proMngDelete` 액션 대상(`SAP__self.proMngDelete(SAP__self.ProgressManagerType)`)에 바인딩 파라미터 `_it` 기준 경로(`_it/_Request/_Promanager`)를 재조회하는 `Common.SideEffects` 정의. (기존 `ProgressManagerType` 대상 `ProMngDeleteRefresh` / `ProMngDeleteBoundRefresh` 정의는 제거)
* **proMngDelete 보완 (`ObjectPageExt.controller.js`)**:
  - `proMngDelete`는 진행담당자 행 컨텍스트에 바인딩된 액션이라 위 SideEffects가 부모(요청) 화면의 진행담당자 테이블까지 전달되지 않아, 삭제 후에도 Draft 화면에 행이 남는 문제가 있었습니다.
  - 기존 XHR 감시 로직에서 `proMngDelete` POST 요청이 성공(2xx)하면 부모 컨텍스트에서 `requestSideEffects([{ $NavigationPropertyPath: "_Promanager" }])`를 호출하여 테이블을 재조회합니다. 재조회 시 활성 행 필터가 적용되어 삭제된 행이 즉시 사라집니다.

```javascript
// ObjectPageExt.controller.js — proMngDelete 성공 시 진행담당자 테이블 재조회
if (sMethod === "POST" && typeof vBody === "string" && vBody.indexOf("proMngDelete") !== -1) {
    self.addEventListener("load", function () {
        if (self.status >= 200 && self.status < 300) {
            refreshProManagerTable(oView); // oContext.requestSideEffects([{ $NavigationPropertyPath: "_Promanager" }])
        }
    });
}
```

```xml
<!-- reqDelete (요청사항 삭제) SideEffects -->
<Annotations Target="SAP__self.MainType">
    <Annotation Term="Common.SideEffects" Qualifier="ReqDeleteRefresh">
        <Record Type="Common.SideEffectsType">
            <PropertyValue Property="SourceActions">
                <Collection>
                    <String>com.sap.gateway.srvd.zsp_itsm_p_request_ui.v0001.reqDelete</String>
                    <String>SAP__self.reqDelete</String>
                </Collection>
            </PropertyValue>
            <PropertyValue Property="TargetEntities">
                <Collection>
                    <NavigationPropertyPath>/com.sap.gateway.srvd.zsp_itsm_p_request_ui.v0001.Container/Main</NavigationPropertyPath>
                </Collection>
            </PropertyValue>
            <PropertyValue Property="TargetProperties">
                <Collection>
                    <PropertyPath>Delflag</PropertyPath>
                </Collection>
            </PropertyValue>
        </Record>
    </Annotation>
</Annotations>

<!-- proMngDelete 논리삭제 후 처리담당자 테이블 새로고침 (바인딩 파라미터 _it 기준 경로) -->
<Annotations Target="SAP__self.proMngDelete(SAP__self.ProgressManagerType)">
    <Annotation Term="Common.SideEffects" Qualifier="ProMngDeleteActionRefresh">
        <Record Type="Common.SideEffectsType">
            <PropertyValue Property="TargetEntities">
                <Collection>
                    <NavigationPropertyPath>_it/_Request/_Promanager</NavigationPropertyPath>
                </Collection>
            </PropertyValue>
        </Record>
    </Annotation>
</Annotations>
```

<br>

#### 12) annotation.xml & manifest.json — 목록 진행/완료/전체 탭 (Quick Variant Selection)

요청 목록 테이블 툴바에 진행상태(`Zstat`) 기준 탭 3개를 추가했습니다. 탭 옆에는 FilterBar 조건이 적용된 건수가 표시됩니다.

* **annotation.xml**: `UI.SelectionVariant` 3종 정의.
  - `#InProgress`(진행): `Zstat` = `N`/`P`/`R`/`W`/`T` (생성·진행·검토·대기·테스트)
  - `#Completed`(완료): `Zstat` = `S` (해결)
  - `#All`(전체): 조건 없음
* **manifest.json**: `LineItem > tableSettings`에 `quickVariantSelection`을 지정하여 탭을 테이블 툴바에 표시(`hideTableTitle`, `showCounts`).

```json
"tableSettings": {
  "type": "GridTable",
  "quickVariantSelection": {
    "paths": [
      { "annotationPath": "com.sap.vocabularies.UI.v1.SelectionVariant#InProgress" },
      { "annotationPath": "com.sap.vocabularies.UI.v1.SelectionVariant#Completed" },
      { "annotationPath": "com.sap.vocabularies.UI.v1.SelectionVariant#All" }
    ],
    "hideTableTitle": true,
    "showCounts": true
  }
}
```

<br>

#### 13) ListReportExt.controller.js — 목록 탭 도움말 Popover

탭(진행/완료/전체) 바로 오른쪽에 `sap-icon://hint` 버튼을 두고, 누르면 각 탭의 기준을 설명하는 Popover를 엽니다(다시 누르면 닫힘).

* mdc Table은 Quick Filter를 툴바의 `between` aggregation에 넣으므로, 같은 aggregation의 Quick Filter 바로 다음 위치에 버튼을 삽입합니다. 테이블이 Quick Filter를 다시 붙이면 순서가 바뀌므로 렌더링 후마다 위치를 재확인합니다.
* 안내 문구는 `i18n.properties`(`tabHelpTitle`, `tabHelpText`)에서 관리하며 `FormattedText`로 표시합니다.

```javascript
// attachQuickFilterHelp — Quick Filter 바로 뒤에 도움말 버튼 배치
var iFilterIdx = oToolbar.indexOfBetween(oQuickFilter);
oToolbar.insertBetween(oButton, iFilterIdx + 1);

// _openTabHelp — i18n 문구를 Popover로 표시
this._oTabHelpPopover = new Popover({
    title: "{i18n>tabHelpTitle}",
    placement: "Bottom",
    contentWidth: "20rem",
    content: [new FormattedText({ htmlText: "{i18n>tabHelpText}" })]
});
```

<br>

#### 14) CustomFilterProMngName.fragment.xml & ListReportExt.js — 진행 담당자명 커스텀 필터 (MultiInput 토큰)

진행담당자 이름(`Mngname`)으로 요청을 검색하는 커스텀 필터 필드를 FilterBar에 추가했습니다. 여러 이름을 토큰으로 입력하면 OR 조건으로 조회합니다.

* **manifest.json**: `@com.sap.vocabularies.UI.v1.SelectionFields > filterFields`에 `CustomFilterProMngName`(라벨 `{i18n>filterProMngName}`, `availability: "Default"`, `_Promanager/Manager` 다음 위치)을 등록하고, `sap.fe > macros > filter > customFilterOperators`에 커스텀 연산자 `...ListReportExt.filterProMngName`을 선언.
* **CustomFilterProMngName.fragment.xml**: `sap.m.MultiInput`(값 도움말 없음). 입력 후 Enter/포커스 이탈 시 토큰으로 변환하고, `filterValues>` 바인딩을 `CustomData`로 받아 변형/앱 상태가 바뀌면 토큰을 다시 동기화합니다.
* **ListReportExt.js (필터 핸들러 모듈)**:
  - 토큰 값을 쉼표로 합쳐 `CustomFilterFieldContentWrapper.setConditions()`로 조건을 기록합니다(양방향 바인딩으로 FilterBar에 전달).
  - 커스텀 `Operator`는 생성자에 `format`/`parse`/`getModelFilter`를 넘겨 등록하며, 이미 등록된 인스턴스는 `tokenParseRegExp`/`test` 등을 보정합니다. 모듈 로드 시 동기 등록하여 `setFilterValues` / `StateUtil`이 즉시 연산자를 찾을 수 있게 했습니다.
  - 값이 비면 FE `FilterConverter`가 건너뛰는 `$search` 더미 필터를 반환하여 전체 조회되도록 처리했습니다.

```javascript
// ListReportExt.js — 토큰별 _Promanager Lambda(any) 필터를 OR로 결합
var aFilters = aParts.map(function (sPart) {
    return new Filter({
        path: "_Promanager",
        operator: FilterOperator.Any,
        variable: "p",
        condition: new Filter("p/Mngname", FilterOperator.Contains, sPart)
    });
});
return new Filter({ filters: aFilters, and: false });
```

<br>

#### 15) ListReportExt.controller.js — 진행 담당자명 기본값 (로그인 사용자)

목록 최초 조회 시 로그인 사용자를 진행 담당자명 필터의 기본값으로 세팅한 뒤 검색합니다.

* FLP `UserInfo` 서비스로 로그인 사용자 ID를 얻고, `OperManager` 엔티티에서 `Uname`(시스템 ID)이 일치하는 운영담당자의 `Mngname`을 조회합니다. 일치하는 담당자가 없으면 `"미지정"`을 기본값으로 사용합니다.
* `onBeforeStateApplied`에서 FilterBar를 일시 정지(suspend)해 두고, `onAfterStateApplied`에서 기본값을 `setFilterValues`로 적용한 다음 정지를 해제하며 검색합니다. 정지가 해제되지 않으면 목록이 빈 채로 남으므로 8초 안전 타이머로 강제 해제합니다.
* 사용자가 저장한 변형(Variant)이 선택되었거나 URL/변형으로 이미 담당자 조건이 들어온 경우에는 기본값으로 덮어쓰지 않습니다.

```javascript
// ListReportExt.controller.js — 시스템 ID(Uname)로 운영담당자 이름 조회
var oListBinding = oModel.bindList("/OperManager", undefined, undefined, [oFilter], {
    $select: ["Manager", "Mngname", "Uname"]
});
oListBinding.requestContexts(0, 1).then(function (aContexts) {
    // 일치 → Mngname, 불일치 → "미지정"
});

// 기본값 적용
oExtensionAPI.setFilterValues("CustomFilterProMngName", sOperatorName, sDefaultFilterValue);
```

<br>

#### 16) ListReportExt.controller.js — 새로고침/뒤로가기 시 필터 및 탭 유지

브라우저 새로고침이나 뒤로가기로 목록에 돌아올 때 사용자가 설정한 필터와 선택한 탭이 기본값으로 초기화되던 문제를 해결했습니다.

* FE는 iAppState에 현재 화면 상태가 없으면 `onBeforeStateApplied`/`onAfterStateApplied`를 모두 건너뛰므로, 이 경우를 FilterBar의 첫 `search` 이벤트(`_attachDefaultFilterFallback`)에서 처리합니다.
* 검색/필터 변경 시마다 FilterBar 조건(`$` 접두어 FE 내부 키 제외)을 `sap/ui/util/Storage`(session)에 저장하고, 선택한 탭 키도 별도로 저장합니다.
* 복원 시 저장된 조건을 `StateUtil.applyExternalState`로 적용합니다. 저장된 상태에 담당자 조건이 없으면 사용자가 직접 비운 것으로 보고 기본값을 다시 넣지 않습니다. 저장된 탭을 선택한 뒤 다시 검색합니다.
* 저장된 탭으로 새로고침했을 때 목록이 데이터 없이 멈추던 문제(기본값 적용 Promise를 `aPromises`에 넣어 상태 적용과 서로 대기)를 함께 수정했습니다.

```javascript
// ListReportExt.controller.js — 필터 상태 저장 (session storage)
var oSessionStorage = new Storage(Storage.Type.session, "zsp.itsm.zspfrequest");

function storeFilterState(oFilterBar) {
    return StateUtil.retrieveExternalState(oFilterBar).then(function (oState) {
        var mFilter = (oState && oState.filter) || {};
        var mStored = {};
        Object.keys(mFilter).forEach(function (sKey) {
            if (sKey.charAt(0) !== "$" && mFilter[sKey] && mFilter[sKey].length) {
                mStored[sKey] = mFilter[sKey];
            }
        });
        oSessionStorage.put("filterState", JSON.stringify(mStored));
    });
}
```

<br>

#### 17) CustomFilterSolutionFlag.fragment.xml & SolutionFlagFilter.js — 솔루션 구분 필터 (중복 제거)

표준 `SolutionFlag` 필터는 Object Page용 값 목록(고객별·솔루션별 1행)을 사용하므로 같은 솔루션이 고객 수만큼 반복 표시되었습니다. 목록 화면에는 노출된 `SolutionFlag` 엔티티셋에서 고유 솔루션 코드만 보여주는 커스텀 필터를 사용합니다.

* **manifest.json**: `filterFields`에 `CustomFilterSolutionFlag`(라벨 `{i18n>filterSolutionFlag}`, `Custlevel` 다음 위치) 등록.
* **CustomFilterSolutionFlag.fragment.xml**: `/SolutionFlag`에 바인딩한 `MultiComboBox`. `selectionFinish` 시 선택 키를 조건으로 기록하고, `filterValues>` 포매터로 변형/앱 상태를 선택 상태에 반영합니다.
* **SolutionFlagFilter.js**: 진행 담당자명 필터와 같은 방식의 커스텀 연산자를 등록하며, 선택한 코드를 `SolutionFlag eq` OR 필터로 변환합니다.

```xml
<MultiComboBox
    id="CustomFilterSolutionFlagInput"
    core:require="{ handler: 'zsp/itsm/zspfrequest/ext/controller/SolutionFlagFilter' }"
    selectionFinish="handler.onSelectionFinish"
    items="{ path: '/SolutionFlag', sorter: { path: 'SolutionFlag' }, templateShareable: false }">
    <core:Item key="{SolutionFlag}" text="{SolutionFlagText}" />
</MultiComboBox>
```

<br>

#### 18) annotation.xml — 요청유형 필터를 고객등급 드롭다운으로 교체

FilterBar의 요청유형(`ReqType`) 필터를 제거하고 고객등급(`Custlevel`) 필터를 추가했습니다. `Common.ValueListWithFixedValues`를 지정하여 드롭다운(MultiComboBox) + 토큰 형태로 표시됩니다. 표준 `SolutionFlag` 필터는 17번 커스텀 필터로 대체했습니다.

* 로컬 `UI.SelectionFields`가 백엔드 MDE의 `@UI.selectionField`를 덮어쓰므로, 필터 목록 변경 시 이 어노테이션도 함께 수정해야 합니다.

```xml
<Annotations Target="SAP__self.MainType/Custlevel">
    <Annotation Term="Common.ValueListWithFixedValues" Bool="true"/>
</Annotations>
<Annotation Term="UI.SelectionFields">
    <Collection>
        <PropertyPath>Custlevel</PropertyPath>
        <PropertyPath>Zstat</PropertyPath>
        <PropertyPath>ReqDate</PropertyPath>
        <PropertyPath>_Promanager/Manager</PropertyPath>
    </Collection>
</Annotation>
```

<br>

#### 19) annotation.xml — 고객업체/담당자/일자 변경 시 Side Effects 확장

Object Page에서 값이 바뀌면 백엔드 Determination 결과가 즉시 화면에 반영되도록 Side Effects를 확장했습니다.

* **고객업체코드(`Custno`) 변경 (`CustnoChange`)**:
  - 시작일(`StartDate`)과 완료예정일(`PlanDate`)을 다시 읽어옵니다.
  - 백엔드(`setDefault`)가 솔루션 구분을 초기화하므로 `SolutionFlag` / `SolutionFlagText`를 갱신합니다.
  - 솔루션 구분은 고객업체가 입력되기 전까지 잠겨 있으며(백엔드 인스턴스 Feature Control), `__FieldControl/SolutionFlag`를 재조회하여 고객 입력 즉시 입력 가능 상태로 바뀝니다.
  - 고객담당자 연락처 카드(`_PersnoContact`)도 함께 갱신합니다.
* **고객담당자(`Persno`) 변경 (`PersnoChange`)**: 담당자명(`Persname`)과 연락처 카드(`_PersnoContact`) 갱신.
* **난이도(`Zlevel`) / 시작일(`StartDate`) 변경 (`ZlevelChange`, `StartDateChange`)**: 완료예정일(`PlanDate` = 시작일 + 난이도별 일수, 백엔드 `setPlanDate`) 갱신.

```xml
<!-- CustnoChange TargetProperties / TargetEntities (추가분) -->
<PropertyPath>StartDate</PropertyPath>
<PropertyPath>PlanDate</PropertyPath>
<PropertyPath>SolutionFlag</PropertyPath>
<PropertyPath>SolutionFlagText</PropertyPath>
<PropertyPath>__FieldControl/SolutionFlag</PropertyPath>
...
<NavigationPropertyPath>_PersnoContact</NavigationPropertyPath>

<Annotation Term="Common.SideEffects" Qualifier="StartDateChange">
    <Record Type="Common.SideEffectsType">
        <PropertyValue Property="SourceProperties">
            <Collection><PropertyPath>StartDate</PropertyPath></Collection>
        </PropertyValue>
        <PropertyValue Property="TargetProperties">
            <Collection><PropertyPath>PlanDate</PropertyPath></Collection>
        </PropertyValue>
    </Record>
</Annotation>
```

<br>

#### 20) FieldHelpExt.controller.js — 난이도/공수시간 필드 도움말 Popover

Object Page의 난이도(`Zlevel`), 공수시간(`ManHours`) 필드 옆에 `sap-icon://hint` 버튼을 추가하고, 누르면 계산 기준을 안내하는 Popover를 엽니다.

* **manifest.json**: `sap.ui.controllerExtensions`에 `ObjectPageController` 확장 `FieldHelpExt`를 추가 등록.
* FE가 폼 요소에 부여하는 고정 ID(`...::FormElement::DataField::<Property>`)로 대상 필드를 찾아 `FormElement.addField()`로 버튼을 붙입니다. 최초 표시 시에는 `onAfterBinding` 시점에 폼이 없으므로 `onPageReady`에서도 한 번 더 시도합니다.
* 문구는 `i18n.properties`(`zlevelHelpTitle/Text`, `manHoursHelpTitle/Text`)에서 관리합니다.

```javascript
// FieldHelpExt.controller.js
var mFieldHelp = {
    Zlevel: "zlevel",
    ManHours: "manHours"
};
...
oFormElement.addField(new Button({
    icon: "sap-icon://hint",
    type: "Transparent",
    tooltip: "{i18n>fieldHelpTooltip}",
    layoutData: new ColumnElementData({ cellsSmall: 2, cellsLarge: 1 }),
    press: function (oEvent) {
        oController._openFieldHelp(oEvent.getSource(), sKey);
    }
}));
```

<br>

#### 21) tiptap.js & editor.css — 에디터 이미지 크기 조절 및 형광펜

요청내역/처리내역 Tiptap 에디터에 기능 두 가지를 추가했습니다.

* **이미지 크기 조절**: Image 확장에 `resize` 옵션을 켜서 네 모서리 핸들로 크기를 조절합니다(최소 40px, 비율 유지). `editor.css`에 리사이즈 컨테이너/핸들 스타일을 추가했습니다.
* **형광펜**: 툴바에 `형광펜` 버튼을 추가했습니다. 누르면 색상 패널(노랑·초록·하늘·분홍·주황)이 열리고, 선택한 색을 `setBackgroundColor`로 적용합니다. `형광펜 지우기`로 해제합니다(`.cm-highlight-panel`, `.cm-highlight-swatch` 스타일).

```javascript
// tiptap.js — Image 확장 resize 설정 (번들 내 발췌)
resize: {
    enabled: true,
    directions: ["top-left", "top-right", "bottom-left", "bottom-right"],
    minWidth: 40,
    minHeight: 40,
    alwaysPreserveAspectRatio: true
}

// 형광펜 색상 적용 / 해제
editor.chain().focus().setBackgroundColor(color).run();
editor.chain().focus().unsetBackgroundColor().run();
```



<br>

#### 22) tiptap.js / editor.css — 작성 중 툴바·링크·형광펜 패널 상단 고정

에디터(본문 또는 툴바)에 포커스가 있는 동안, 스크롤해도 툴바와 링크/형광펜 패널이 화면 상단에 고정되도록 했습니다. 번들에서 툴바(`.cm-toolbar`)와 두 패널(`.cm-link-panel`, `.cm-highlight-panel`)을 `.cm-sticky-top` 래퍼로 묶고, CSS에서 `:focus-within`일 때만 `position: sticky`를 적용합니다. `.cm-editor`의 `overflow: hidden`은 sticky를 막기 때문에 `overflow: clip`으로 바꿨습니다. zspf_custmaster, zspf_notice, zspf_request에 같은 변경을 적용했습니다.

```css
.cm-editor { overflow: clip; }
.cm-editor:focus-within .cm-sticky-top {
  position: sticky; top: 0; z-index: 5;
  background: var(--sapToolbar_Background, #fafbfc);
  box-shadow: 0 2px 6px rgba(0, 0, 0, .06);
}
```

<br>

#### 23) annotation.xml — 고객업체코드 변경 시 진행상태(Zstat) Side Effects 추가

백엔드 `setDefault`(create / `Custno` 변경 시 실행)가 진행상태(`Zstat`)가 비어 있으면 `'N'`으로 채우도록 바뀌어, `CustnoChange`의 TargetProperties에 진행상태와 그 텍스트·색상 필드를 추가했습니다. 고객업체코드를 입력하면 진행상태가 즉시 화면에 반영됩니다.

```xml
<!-- CustnoChange TargetProperties (추가분) -->
<PropertyPath>Zstat</PropertyPath>
<PropertyPath>StatusText</PropertyPath>
<PropertyPath>ZstatCriticality</PropertyPath>
```
