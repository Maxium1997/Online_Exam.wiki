* `account/login`：登入 `login`
* `account/logout`：登出 `logout`

## 主頁面
* `/^$/`：主頁面 **`Homepage`** 
* `/^report$/`：問題回報 **`report`**
 

***

## 系統管理員功能
### 使用者管理
* `/user/list`：使用者列表 `user_list`
### 單位管理
* `/user/unit_list`：單位列表 `unit_list`
* `/user/unit_list/create`：新增列表 `unit_create`

***

## 考試管理員功能
### 考試管理
* `/exam`：考試列表 `exam_list`
### 考卷管理
* `/exam/testpaper/list`：考卷列表 `testpaper_list`
* `/exam/testpaper/create`：建立考卷 `testpaper_create`
* `/exam/testpaper/<testpaper_id>/content`：考卷內容 `view_testpaper_content`
* `/exam/testpaper/<testpaper_id>/edit`：編輯考卷 `testpaper_edit`
* `/exam/testpaper/<testpaper_id>/<question_type>/auto_pick`：自動選題 `auto_pick`
* `/exam/testpaper/<testpaper_id>/<question_type>/manual_pick`：人工選題 `manual_pick`
### 受測者群組管理
* `/exam/testee_group`：受測者群組列表 `testee_group_list`

***

## 題庫管理員功能
* `/question`：顯示審核過的題目 `tbmanager_question_list`
* `/question/review`：審核題目列表
* `/question/(?P<question_id>[0-9]+)/pass`：審核題目通過 `question_pass`
* `/question/(?P<question_id>[0-9]+)/reject`：審核題目未通過 `question_reject`
* `/question/(?P<question_id>[0-9]+)/edit`：編輯題目 `question_edit`

***

## 題庫操作員功能
* `/operator`：顯示尚未審核題目 `tboperator_question_list`
* `/operator/submit/(?P<question_id>)`：將尚未審核題目提交給題庫管理員 `question_submit`
* `/operator/(?P<kind>(listening|reading))/question_create`：輸入聽力試題、閱讀試題 `question_create`
* `/operator/(?P<question_id>)/edit`：將尚未審核題目提交給題庫管理員 `question_edit`

***

## 受測者功能
### 平時練習
* `/testee`：受測者主頁，會顯示自我成績 `testee_score_list`
* `/testee/exam_list`：受測者顯示已的測驗及未完成的測驗 `tester_exam_list`
* `/testee/(?P<answersheet_id>)/content`：受測者觀看已完成測驗的試卷內容（題目、選項、受測者選擇、正確答案）`view_answersheet_content`
* `/testee/practice/(?P<kind>(listening|reading))`：受測者選擇練習閱讀或是聽力 `testee_practice_create`
* `/testee/practice/(?P<exam_id>)`：受測者開始測驗 `testee_start_practice`