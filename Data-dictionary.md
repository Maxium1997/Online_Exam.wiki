* 管理員：root
* 受測人員：Testee
* 成績檢閱者：Viewer
* 考試管理員：TestManager
* 題庫管理員：TBManager
* 題庫操作員：TBOperator
* 題庫：TestBank (TB)

## alcpt_user（使用者）
* reg_id：使用者id `Char、unique`
* name：使用者姓名 `Char`
* email：使用者信箱 `Email`
* email_is_verified：信箱是否驗證 `Boolean`
* gender：使用者性別 `PositiveSmallInteger`
* privilege：使用者權限 `PositiveSmallInteger`
* created_time：建立時間 `Datetime`
* update_time：更新時間 `Datetime`

## alcpt_student（學生）
* stu_id：學生id `Char、unique`
* user：使用者 `OneToOne(User)`
* department：學生科系id `FK(Department)`
* grade：學生年班 `PositiveSmallInteger`
* squadron：學生中隊id `FK(Squadron)`

## alcpt_department（科系）
* name：科系名稱 `Char, unique`

## alcpt_squadron（中隊）
* name：中隊名稱 `Char, unique`
 
## alcpt_testpaper（考卷）
* name：考卷名稱 `Char`
* created_time：考卷建立時間 `Datetime`
* created_by：考卷建立者 `FK(User)`
* is_testpaper：是考試卷,否則為練習卷 `default=0`
* update_time：考卷編輯後最新時間 `Datetime`
* valid：考卷是否能用 `Boolean, default=False`

## alcpt_exam（測驗）
* name：測驗名稱 `Char`
* exam_type：測驗類型 `PositiveSmallInteger, default=2`
* testpaper：試卷 `FK(TestPaper)`
* group：測驗使用團體 `FK(Group)`
* use_freq：使用次數 `Integer, default=0`
* modified_times：修改次數 `Integer, default=0`
* start_time：考試開始時間 `Datetime`
* created_time：考試建立時間 `Datetime`
* duration：考試可使用時間 `PositiveSmallInteger, default=-1`
* created_by：考試建立者 `FK(User)`
* finish_time：考完的時間 `Datetime`
* is_public：是否是私人考試 `Boolean, default=False`

## alcpt_question（問題）
* q_type：問題題型 `PositiveSmallInteger`
* q_file：問題檔案 `Text`
* q_content：問題題目 `Text`
* difficulty：問題難易度 `PositiveSmallInteger, default=0`
* issued_freq：使用次數 `Integer, default=0`
* correct_freq：答對次數 `Integer, default=0`
* created_time：建立時間 `Datetime`
* created_by：問題建立者 `FK(User)`
* update_time：修改時間 `Datetime`
* last_updated_by：誰最後修改 `FK(User)`
* is_valid：問題是否審核通過 `Boolean, default=False
* used_to：問題使用在哪些考卷 `M2M(TestPaper)`
* faulted_reason：問題的錯誤原因 `Char, default=""`
* state：題目狀態 `SmallInteger, default=0`
> 0：暫存<br>
> 1：審核通過<br>
> 2：審核未通過<br>
> 3：等待審核<br>
> 4：被回報錯誤<br>
> 5：被回報錯誤，已處理

## alcpt_choice（選項）
* c_content：選項內容 `Char`
* question：屬於哪一題的選項 `FK(Question)`
* is_answer：此選項是否為該題答案`Boolean, default=False`

## alcpt_answersheet（答案卷）
* exam：答案卷使用在哪場考試 `FK(Exam)`
* user：哪位測試者的答案卷 `FK(User)`
* finish_time：此答案卷產生時間 `Datetime`
* is_finished：測試者是否完成作答 `Boolean, default=False`
* score：成績 `PositiveSmallInteger`

## alcpt_answer（答案）
* answer_sheet：此答案是屬於哪張答案卷 `FK(AnswerSheet)`
* question：此答案是哪一題的答案 `FK(Question)`
* selected：受測者選的答案 `SmallIntegerField`

## alcpt_optionlist（選項順序）
* answer：此選項順序的答案是 `FK(Answer)`
* choice：此選項所對應的題目選項 `FK(Choice)`
* added_time：此題的建立時間 `DateTime`

## alcpt_group（受測者名單）
* name：受測者名單的名稱 `Char, unique`
* member：受測者名單的成員 `ManyToMany(Student)`
* created_by：受測者名單建立者 `FK(User)`
* update_time：受測者名單更新時間 `Datetime`
* created_time：受測者名單成立時間 `Datetime`

## alcpt_proclamation（公告）
* title：公告標題 `Text`
* text：公告內容 `Text`
* is_public：公告是否可顯示 `Boolean, default=False`
* created_time：公告創立時間 `Datetime`
* create_by：公告創建者 `FK(User)`

## alcpt_reportcategory（回報種類）
* name：回報的名稱 `Char`
* responsibility：回報處理者 `PositiveSmallInteger`

## alcpt_report（回報制度）
* category：回報種類 `FK(ReportCategory)`
* question：回報的題目 `FK(Question)`
* reply：給發問者的回覆 `Text`
* supplement_note：補充說明 `Text`
* create_by：公告創建者 `FK(User)`
* state：回報狀態 `SmallInteger, default=0`
> 0：暫存<br>
> 1：待處理<br>
> 2：處理中<br>
> 3：已解決<br>
* create_by：回報創建者 `FK(User)`
* resolved_by：回報處理者 `FK(User)`