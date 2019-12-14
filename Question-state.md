題目共有六種**狀態** `state`：<br>
**saved** 暫存<br>
**passed** 審核通過<br>
**rejected** 審核未通過<br>
**pending** 等待<br>
**fault** 回報錯誤<br>
**handled** 錯誤，已處理
***
說明如下：
* saved（暫存）：所有新增題目，狀態均為 saved。當題目被送出給題庫管理員審核時，其狀態改為 pending
* pending（等待審核）：所有等待題庫管理員審核的題目，狀態均為 pending。如審核通過，狀態改為 passed；如未通過，狀態為 rejected。管理員可填寫原因，rejected 題目將退回給原建立者進行修改
* passed（審核通過）：管理員審核通過之題目狀態為 passed，成為題庫中的正式題目
* rejected（審核不通過）：管理員審核不通過之題目狀態為 rejected，系統將審核不通過的題目退回給原建立者修改
* fault（回報錯誤）：狀態為 passed 的題目，可在平時練習中，由應試人員發現並回報錯誤，該題不會刪除，而是標記為 fault，題庫管理員可進行審視並修改，修改完成後，產生新題，原題狀態改為 handled，以避免造成後續困擾
* handled（已處理）：狀態為 fault 的題目，經管理員修改完成後之狀態