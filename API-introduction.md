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
### 考試管理
* `/exam`：考試列表 **_完成_** `exam_list`
* `/exam/create`：建立考試 **_完成_** `exam_create`
* `/exam/create/<exam_id>/edit`：編輯考試 **_未完成_** `exam_edit`
* `/exam/create/<exam_id>/delete`：刪除考試 **_未完成_** `exam_delete`

### 考卷管理
* `/exam/testpaper/list`：考卷列表 **_完成_** `testpaper_list`
* `/exam/testpaper/create`：新增考卷 **_完成_** `testpaper_create`
* `/exam/testpaper/<testpaper_id>/content`：檢視考卷 **_完成_** `view_testpaper_content`
* `/exam/testpaper/<testpaper_id>/edit`：編輯考卷 **_完成_** `testpaper_edit`
* `/exam/testpaper/<testpaper_id>/delete`：刪除考卷 **_完成_** `testpaper_delete`
* `/exam/testpaper/<testpaper_id>/<question_type>/auto_pick`：考卷自動選題 **_完成_** `auto_pick`
* `/exam/testpaper/<testpaper_id>/<question_type>/manual_pick`：考卷手動選題 **_完成_** `manual_pick`

### 受測者群組管理
* `/exam/testee_group`：受測者群組列表 **_完成_** `testee_group_list`
* `/exam/testee_group/create`：建立受測者群組 **_完成_** `testee_group_create`
* `/exam/group/<group_id>/edit`：編輯受測者群組 **_完成_** `testee_group_edit`

***

### 題庫管理員功能
* `/question`：題庫管理員的題目列表 **_完成_** `tbmanager_question_list`
* `/question/review`：審核題目列表 **_完成_** `question_review`
* `/question/<question_id>/pass`：試題審核通過 **_完成_** `question_pass`
* `/question/<question_id>/reject`：試題退回 **_完成_** `question_reject`
* `/question/<question_id>/edit`：編輯試題 **_完成_** `question_edit`

***

### 題庫操作員功能
* `/operator`：題員操作員的題目列表 **_完成_** `tboperator_question_list`
* `/operator/submit/<question_id>`：送審題目 **_完成_** `question_submit`
* `/operator/<question_id>/edit`：編輯題目 **_完成_** `operator_edit`
* `/operator/<question_id>/delete`：刪除題目 **_完成_** `question_delete`

***

## 成績檢閱者功能
* `/score`：所有考試的名稱及平均成績 **_未完成_** `all_exam_score_list`
* `/score/pie$`：單一考試成績圓餅圖 **_未完成_** `score_pie` 
* `/score/<exam_id>`：顯示該次考試所有人的成績 **_未完成_** `show_given_exam`
* `/score/testee/<user_id>`：顯示該受測者的歷次成績 **_未完成_** `show_given_testee`
* 可以以中隊、系別、年班查看成績

***

## 受測者功能
### 檢閱成績
* `/viewer`：成績頁面 **_完成_** `exam_score_list`
* `/viewer/<exam_id>/detail`：成績詳細頁面 **_未完成_** `exam_score_detail`

### 平時練習
* `/testee`：成績紀錄 **_完成_** `testee_score_list`
* `/testee/exam/list`：測驗紀錄 **_完成_** `testee_exam_list`
* `/testee/exam/start/<exam_id>`：開始測驗 **_完成_** `testee_start_exam`
* `/testee/exam/answering/<exam_id>/<answer_id>`：答題中 **_完成_** `testee_answering`
* `/testee/answer_sheet/content/<answersheet_id>`：檢視答案卷內容 **_完成_** `view_answersheet_content`
* `/testee/practice/<kind>(listening|reading)`：建立（聽力｜閱讀）練習 **_完成_** `testee_practice_create`