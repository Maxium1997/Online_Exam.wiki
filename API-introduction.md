## 主頁面
* `/`：關於本系統 `about`
* `/download_system_pdf`：下載本系統相關簡報 `download_system_pdf`
* `/download_OM_pdf`：下載本系統操作手冊 `download_OM_pdf`

### 本系統權限介紹（未完成）
* `/about/SystemManager`：關於系統管理員 `about_SystemManager`
* `/about/TestManager`：關於考試管理員 `about_TestManager`
* `/about/TBManager`：關於題庫管理員 `about_TBManager`
* `/about/TBOperator`：關於題目操作員 `about_TBOperator`
* `/about/Viewer`：關於成績檢閱者 `about_Viewer`
* `/about/Testee`：關於受測者 `about_Testee`

### 本系統操作手冊
* `/operation_manual/System`：系統操作手冊 `OM_System`
* `/operation_manual/Report`：回報系統操作手冊 `OM_Report`
* `/operation_manual/User`：使用者操作手冊 `OM_User`
* `/operation_manual/SystemManager`：系統管理員操作手冊 `OM_SystemManager`
* `/operation_manual/TestManager`：考試管理員操作手冊 `OM_TestManager`
* `/operation_manual/TBManager`：題庫管理員操作手冊 `OM_TBManager`
* `/operation_manual/TBOperator`：題目操作員操作手冊 `OM_TBOperator`
* `/operation_manual/Viewer`：成績檢閱者操作手冊 `OM_Viewer`
* `/operation_manual/Testee`：受測者操作手冊 `OM_Testee`

***

## 問題回報系統
* `/report`：問題回報 `report`
* `/report/<question_id>`：問題回報（試題） `report_question`
* `/report/list`：問題回報列表（使用者） `report_list`
* `/report/<report_id>/detail`：問題回報詳細資訊 `report_detail`
* `/report/<report_id>/view`：檢閱問題回報詳細資訊 `view_report_detail`
* `/report/list/<responsibility>(SystemManager | TestManager | TBManager)`：使用者問題回報列表 `responsible_report_list`
* `/report/reply/<report_id>`：問題回報回覆 `report_reply`
* `/report/<report_id>/done`：問題回報完成處理 `report_done`

***

## 公告系統
* `/proclamation`：公告頁面 `Homepage`
* `/proclamation/create`：建立公告 `proclamation_create`
* `/<proclamation_id>/detail`：公告詳細資訊 `proclamation_detail`
* `/<proclamation_id>/edit`：編輯公告 `proclamation_edit`
* `/<proclamation_id>/delete`：刪除公告 `proclamation_delete`

***

##使用者通知中心
* `/<action>(read | delete)`：已讀／刪除訊息 `proclamation_toggle`

***

## 電子信箱驗證
* `/email_verification`：電子信箱驗證 `email_verification`
> email verification must provide an email address from the page of email
* `/email_verification_done`：電子信箱驗證 `verify_done`

***

## 使用者系統
* `/accounts/login`：登入 `login`
* `/accounts/logout`：登出 `logout`
* `/accounts/profile`：檢視個人資料 `profile`
* `/accounts/edit/<reg_id>`：編輯個人資料 `profile_edit`
* `/accounts/password/change`：更改密碼 `password_change`
* `/accounts/password/forget`：忘記密碼 `password_forget`
* `/accounts/password/reset`：重設密碼 `password_reset`
* `/accounts/email`：電子信箱頁面 `email`

***

## 系統管理員功能

### 使用者管理
* `/user`：使用者列表 `user_list`
* `/user/create`：建立使用者（單一） `user_create`
* `/user/multiCreate`：建立使用者（多重） `user_multiCreate`
* `/user/<reg_id>/edit`：編輯使用者 `user_edit`
* `/view_profile/<red_id>`：檢閱使用者個人資料 `view_profile`

### 單位管理
* `/unit/list`：單位列表 `unit_list`
* `/unit/create`：新增單位 `unit_create`
* `/unit/<unit_kind>(squadron | department)/<unit_name>`：單位成員列表 `unit_create`
* `/unit/<unit_kind>(squadron | department)/<unit_name>/edit`：單位編輯 `unit_edit`

### 問題類別管理
* `report_category/list`：問題類別列表 `report_category_list`
* `report_category/create`：新增問題類別 `report_category_create`
* `report_category/detail/<category_id>`：問題類別中所有回報 `report_category_detail`
* `report_category/<categroy_id>/edit`：問題類別編輯 `report_category_edit`

***

## 考試管理員功能
### 測驗管理
* `/exam/list`：測驗列表 `exam_list`
* `/exam/create`：建立測驗 `exam_create`
* `/exam/create/<exam_id>/content`：測驗詳細資訊 `exam_content`
* `/exam/create/<exam_id>/edit`：編輯測驗 `exam_edit`
* `/exam/create/<exam_id>/delete`：刪除測驗 `exam_delete`

### 考卷管理
* `/testpaper/list`：考卷列表 `testpaper_list`
* `/testpaper/create`：新增考卷 `testpaper_create`
* `/testpaper/<testpaper_id>/content`：檢視考卷 `view_testpaper_content`
* `/testpaper/<testpaper_id>/edit`：編輯考卷 `testpaper_edit`
* `/testpaper/<testpaper_id>/delete`：刪除考卷 `testpaper_delete`
* `/testpaper/<testpaper_id>/<question_type>/auto_pick`：考卷自動選題 `auto_pick`
* `/testpaper/<testpaper_id>/<question_type>/manual_pick`：考卷手動選題 `manual_pick`

### 受測者群組管理
* `/testee_group/list`：受測者群組列表 `testee_group_list`
* `/testee_group/create`：建立受測者群組 `testee_group_create`
* `/group/<group_id>/edit`：編輯受測者群組 `testee_group_edit`
* `/group/<group_id>/delete`：刪除受測者群組 `testee_group_delete`
* `/group/<group_id>/content`：受測者群組成員 `testee_group_member_list`

***

## 題庫管理員功能
* `/question`：題庫管理員的題目列表 `tbmanager_question_list`
* `/question/review`：審核題目列表 `question_review`
* `/question/<question_id>/pass`：試題審核通過 `question_pass`
* `/question/<question_id>/reject`：試題退回 `question_reject`
* `/question/<question_id>/edit`：編輯試題 `question_edit`

***

## 題庫操作員功能
* `/operator`：題員操作員的題目列表 `tboperator_question_list`
* `/operator/question_multiCreate`：多重新增試題 `question_multiCreate`
* `/operator/submit/<question_id>`：送審試題 `question_submit`
* `/operator/<kind>(listening | reading)/question_create`：多重新增試題 `question_create`
* `/operator/<question_id>/edit`：編輯試題 `operator_edit`
* `/operator/<question_id>/delete`：刪除試題 `question_delete`

***

## 成績檢閱者功能
* `/viewer/exam_score_list`：測驗成績列表 `exam_score_list`
* `/viewer/<exam_id>/detail`：測驗詳細資訊 `exam_score_detail`
* `/viewer/<exam_id>/detail/<reg_id>/info`：檢閱受測者測驗及練習狀況 `view_testee_info`

***

## 受測者功能
### 紀錄
* `/testee`：成績紀錄 `testee_score_list`
* `/testee/exam/list`：測驗及練習紀錄 `testee_exam_list`

### 練習
* `/testee/exam/start/<exam_id>`：開始測驗/練習 `testee_start_exam`
* `/testee/exam/answering/<exam_id>/<answer_id>`：答題中 `testee_answering`
* `/testee/exam/<exam_id>/settle`：結束練習 `testee_settle_exam`

* `/testee/practice/<kind>(listening|reading)/create`：建立（聽力｜閱讀）練習 `testee_practice_create`

* `/testee/answer_sheet/content/<answersheet_id>`：檢視答案卷內容 `view_answersheet_content`