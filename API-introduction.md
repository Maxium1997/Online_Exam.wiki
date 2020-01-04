## 主頁面
* `/^$/`：主頁面 **`home`**
* `/^report/`：問題回報 **`report`**
* `/^email_verification/`：Email驗證 **`email_verification`**

***

## 使用者系統(Registration)
* `accounts/login`：登入 **_完成_** `login`
* `accounts/logout`：登出 **_完成_** `logout`
* `accounts/profile`：檢視個人資料 **_完成_** `profile`
* `accounts/edit/<reg_id>`：編輯個人資料 **_完成_** `profile_edit`
* `accounts/password/change`：更改密碼 **_完成_** `password_change`
* `accounts/password/forget`：忘記密碼 **_完成_** `password_forget`
* `accounts/password/reset`：重設密碼 **_完成_** `password_reset`

***

## 系統管理員功能
### 使用者管理
* `/user`：使用者列表 **_完成_** `user_list`
* `/user/create`：建立使用者（單一） **_完成_** `user_create`
* `/user/multiCreate`：建立使用者（多重） **_完成_** `user_multiCreate`
* `/user/<reg_id>/edit`：編輯使用者 **_未完成_** `user_edit`

### 單位管理
* `/user/unit_list`：單位列表 **_完成_** `unit_list`
* `/user/unit_list/create`：新增單位 **_完成_** `unit_create`
* `/user/unit_list/<department_id>/edit`：編輯科系 **_未完成_** `department_edit`
* `/user/unit_list/<department_id>/delete`：刪除科系 **_未完成_** `department_delete`
* `/user/unit_list/<squadron_name>/edit`：編輯中隊 **_未完成_** `squadron_edit`
* `/user/unit_list/<squadron_name>/delete`：刪除中隊 **_未完成_** `squadron_delete`

### 考試公告管理
* `/user/proclamation/create`：新增公告 **_完成_** `proclamation_create`
* `/user/proclamation/<proclamation_id>/detail`：顯示公告內容 **_完成_** `proclamation_detail`
* `/user/proclamation/<proclamation_id>/edit`：編輯公告 **_完成_** `proclamation_edit`
* `/user/proclamation/<proclamation_id>/delete`：刪除公告 **_完成_** `proclamation_delete`

### 回報管理
* `/user/report_category/list`：回報類別列表 **_完成_** `report_category_list`
* `/user/report_category/create`：新增回報類別 **_完成_** `report_category_create`
* `/user/report_category/detail/<category_id>`：回報類別之所有回報 **_完成_** `report_category_detail`

***

## 考試管理員功能
### 考試管理
* `/exam`：考試列表 **_完成_** `exam_list`
* `/exam/create`：建立考試 **_未完成_** `exam_create`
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
* `/viewer`：成績頁面 **_未完成_** `exam_score_list`

### 平時練習
* `/testee`：成績紀錄 **_完成_** `testee_score_list`
* `/testee/exam/list`：測驗紀錄 **_完成_** `testee_exam_list`
* `/testee/exam/start/<exam_id>`：開始測驗 **_完成_** `testee_start_exam`
* `/testee/exam/answering/<exam_id>/<answer_id>`：答題中 **_完成_** `testee_answering`
* `/testee/answer_sheet/content/<answersheet_id>`：檢視答案卷內容 **_完成_** `view_answersheet_content`
* `/testee/practice/<kind>(listening|reading)`：建立（聽力｜閱讀）練習 **_完成_** `testee_practice_create`