* 管理員：root
* 受測人員：Testee
* 成績檢閱者：Viewer
* 考試管理員：TestManager
* 題庫管理員：TBManager
* 題庫操作員：TBOperator
* 題庫：TestBank (TB)

更改過的為大寫或是箭頭後的詞彙

## alcpt_answersheet（答案卷）
* id：答案卷id `AutoField、PK`
* questions：此答案卷的所有問題 `Text`
* answers：該題目對應的答案 `Text`
* finish_time：此答案卷產生時間 `Datetime`
* is_finished：測試者是否完成作答 `Boolean, default=False`
* score：成績 `PositiveSmallInteger`
* exam_id：考試的id `FK(Exam)`
* user_id：測試者的id `FK(User)`

## alcpt_department（科系）
* id：科系id `AutoField、PK`
* name：科系名稱 `Char, max length=10`

## alcpt_exam（考試）
* id：考試的id `AutoField、PK`
* name：考試名稱 `Char, max length=100`
* exam_type：考試類型 `PositiveSmallInteger, default=2`
* use_freq：使用次數 `Integer, default=0`
* modified_times：修改次數 `Integer, default=0`
* start_time：考試開始時間 `Datetime`
* created_time：考試建立時間 `Datetime`
* duration：考試可使用時間 `PositiveSmallInteger, default=-1`
* finish_time：考完的時間 `Datetime`
* is_public：是否是私人考試 `Boolean, default=False`
* created_by_id：考試建立者id `FK(User)`
* group_id：考試適用團體id `FK(Group)`
* testpaper_id：試卷id `FK(TestPaper)`

## alcpt_group（團體）
* id：團體的id `AutoField、PK`
* name：團體的名稱 `Char, max length=255`
* update_time：團體更新時間 `Datetime`
* created_time：團體成立時間 `Datetime`
* created_by_id：團體建立者 `FK(User)`

## alcpt_group_member（團體內的成員表）
* id：團體內的成員表id `AutoField、PK`
* group_id：團體id `FK(Group)`
* student_id：學生id `FK(Student)`
> 此資料表為系統產生的關聯表，不能更改

## alcpt_proclamation（公告）
* id：公告id `AutoField、PK`
* title：公告標題 `Text, max length=255`
* text：公告內容 `Text, max length=512`
* is_public：公告是否可顯示 `Boolean, default=False`
* created_time：公告創立時間 `Datetime`
* create_by_id：公告創建者 `FK(User)`

## alcpt_question（問題）
* id：問題id `AutoField、PK`
* question_type：問題題型 `PositiveSmallInteger`
* question_file：問題檔案 `Text`
* question：問題題目 `Text`
* option：問題選項 `Text`
* answer：問題答案 `PositiveSmallInteger`
* difficulty：問題難度 `PositiveSmallInteger, default=0`
* issued_freq：使用次數 `Integer, default=0`
* correct_freq：正確次數(該題答對次數） `Integer, default=0`
* created_time：建立時間 `Datetime`
* update_time：修改時間 `Datetime`
* is_valid：是否審核通過 `Boolean, default=False`
* created_by_id：由誰建立 `FK(User)`
* last_updated_by_id：由誰最後修改 `FK(User)`
* state：題目狀態 `SmallInteger, default=0`
> 0：暫存<br>
> 1：審核通過<br>
> 2：審核未通過<br>
> 3：等待審核<br>
> 4：被回報錯誤<br>
> 5：被回報錯誤，已處理

## alcpt_squadron（中隊）
* id：中隊id `AutoField、PK`
* name：中隊名稱 `Char, max length=10`

## alcpt_student（學生）
* id：學生id `AutoField、PK`
* REG_ID：學生學號 **(新增)**
* grade：學生年班 `PositiveSmallInteger`
* department_id：學生科系id `FK(Department)`
* squadron_id：學生中隊id `FK(Squadron)`
* user_id：學生id `OneToOne(User)`
 
## alcpt_testpaper（考卷）
* id：考卷id `AutoField、PK`
* name：考卷名稱 `Char, max length=100`
* created_time：考卷建立時間 `Datetime`
* update_time：考卷編輯後最新時間 `Datetime`
* valid：考卷是否能用 `Boolean, default=False`
* created_by_id：考卷建立者 `FK(User)`

## alcpt_user（使用者）
* id：使用者id `AutoField、PK`
* password -> pw：使用者密碼 
* last_login：最後登入時間 `Datetime`
* reg_id：學號 `Char, max length=10` **(更換)**
* name：使用者姓名 `Char, max length=20`
* gender：使用者性別 `PositiveSmallInteger`
* priviledge：使用者權限 `PositiveSmallInteger`
* created_time：建立時間 `Datetime`
* update_time：更新時間 `Datetime`