* 管理員：root
* 系統管理員：SystemManager
* 考試管理員：TestManager
* 題庫管理員：TBManager
* 題庫操作員：TBOperator
* 成績檢閱者：Viewer
* 受測人員：Testee
* 題庫：TestBank (TB)

## alcpt_User（使用者）
* photo：使用者頭貼 `Image`
* reg_id：使用者id `Char`、`unique`
* name：使用者姓名 `Char`
* email：使用者信箱 `Email`
* email_is_verified：信箱是否驗證 `Boolean`
* gender：使用者性別 `PositiveSmallInteger`
* privilege：使用者權限 `PositiveSmallInteger`
* created_time：建立時間 `Datetime`
* update_time：更新時間 `Datetime`
* identify：身份 `PositiveSmallInteger`
> 1 -> 訪客<br>
> 2 -> 學生<br>
> 3 -> 老師<br>
* introduction：使用者個人簡介 `Text`

## alcpt_Student（學生）
* stu_id：學生id `Char、unique`
* user：使用者 `OneToOne(User)`
* department：學生科系 `FK(Department)`
* grade：學生年班 `PositiveSmallInteger`
* squadron：學生中隊 `FK(Squadron)`

## alcpt_Department（科系）
* name：科系名稱 `Char, unique`

## alcpt_Squadron（中隊）
* name：中隊名稱 `Char, unique`
 
## alcpt_TestPaper（考卷）
* name：考卷名稱 `Char`
* question_list：考卷試題內容 `ManyToMany(Question)`
* created_time：考卷建立時間 `Datetime`
* created_by：考卷建立者 `FK(User)`
* is_testpaper：是考試卷,否則為練習卷 `Boolean` `default=False`
* is_used：是否已被使用 `Boolean` `default=False`
* update_time：考卷編輯後最新時間 `Datetime`
* valid：考卷是否可供測驗用 `Boolean` `default=False`

## alcpt_Exam（測驗）
* name：測驗名稱 `Char` `unique`
* exam_type：測驗類型 `PositiveSmallInteger` `default=2`
* testpaper：試卷 `FK(TestPaper)`
* use_freq：使用次數 `Integer` `default=0`
* modified_times：修改次數 `Integer` `default=0`
* average_score：測驗平均成績 `Float` `default=0`
* start_time：考試開始時間 `Datetime`
* created_time：考試建立時間 `Datetime`
* duration：考試可使用時間 `PositiveSmallInteger` `default=0`
* created_by：考試建立者 `FK(User)`
* finish_time：考試結束時間 `Datetime`
* is_public：是否為公開測驗 `Boolean` `default=False`
* testeeList：受測者名單 `FK(User)`

## alcpt_Question（試題）
* q_type：試題題型 `PositiveSmallInteger`
> 1 -> 聽力/問答<br>
> 2 -> 聽力/簡短對話<br>
> 3 -> 閱讀/文法<br>
> 4 -> 閱讀/名詞片語<br>
> 5 -> 閱讀/段落理解
* q_file：試題檔案 `File`
* q_content：試題題目 `Text`
* difficulty：試題難易度 `PositiveSmallInteger` `default=0`
* issued_freq：使用次數 `Integer` `default=0`
* correct_freq：答對次數 `Integer` `default=0`
* created_time：建立時間 `Datetime`
* created_by：試題建立者 `FK(User)`
* update_time：修改時間 `Datetime`
* last_updated_by：最新修正者 `FK(User)`
* faulted_reason：問題的錯誤原因 `Char` `default=''`
* state：題目狀態 `SmallInteger` `default=6`
> 1：審核通過<br>
> 2：審核未通過<br>
> 3：等待審核<br>
> 4：被回報錯誤<br>
> 5：被回報錯誤，已處理<br>
> 6：暫存

## alcpt_Choice（選項）
* c_content：選項內容 `Char`
* question：屬於哪一題的選項 `FK(Question)`
* is_answer：此選項是否為該題答案`Boolean` `default=False`

## alcpt_AnswerSheet（答案卷）
* exam：答案卷使用在哪次考試 `FK(Exam)`
* user：哪位受測者的答案卷 `FK(User)`
* finish_time：此答案卷產生時間 `Datetime`
* is_finished：測試者是否完成作答 `Boolean` `default=False`
* score：成績 `PositiveSmallInteger` `default=0`

## alcpt_Answer（答案）
* answer_sheet：此答案是屬於哪張答案卷 `FK(AnswerSheet)`
* question：此題目內容是出自哪一試題 `FK(Question)`
* selected：受測者選的答案 `SmallIntegerField` `default=-1`
> selected = -1 means that testee did not answer this question

## alcpt_Group（受測者群組）
* name：受測者群組的名稱 `Char` `unique`
* member：受測者群組的成員 `ManyToMany(User)`
* created_by：受測者群組建立者 `FK(User)`
* update_time：受測者群組更新時間 `Datetime`
* created_time：受測者群組成立時間 `Datetime`
> the user in the member of the group must has the permission of 'Testee'

## alcpt_Proclamation（公告）
* title：公告標題 `Text`
* text：公告內容 `Text`
* is_read：此公告是否被已讀 `Boolean` `default=False`
* is_public：此公告是否為公開 `Boolean` `default=False`
* recipient：接收者 `FK(User)`
* created_time：公告創立時間 `Datetime`
* create_by：公告創建者 `FK(User)`

## alcpt_reportcategory（問題類別）
* name：問題類別的名稱 `Char` `unique`
* responsibility：問題類別負責處理權限 `PositiveSmallInteger` `default=32`
> default=32 means that default is belong to SystemManager

## alcpt_report（問題回報）
* user_notification：使用者通知 `Boolean` `default=False`
* staff_notification：管理員通知 `Boolean` `default=False`
* category：回報種類 `FK(ReportCategory)`
* question：回報的題目 `FK(Question)`
* supplement_note：使用者回報時的補充說明 `Text`
* created_by：回報者 `FK(User)`
* created_time：回報時間 `Datetime`
* resolved_by：回報處理者 `FK(User)`
* resolved_time：回報解決時間 `Datetime`
* state：回報狀態 `SmallInteger, default=1`
> 1：待處理<br>
> 2：處理中<br>
> 3：已解決<br>
> 4：暫存

## alcpt_reply（問題回覆）
* source：來自誰的回覆 `FK(User)`
* content：回覆的內容 `Text`
* created_by：回覆的建立人 `FK(User)`
* created_time：回覆的建立時間 `Datetime`