# Work Inventory
## work add
* url: /work
* method: POST
* parmeter
```json
{"contents": "빨래하기"}
```
* return
  * 성공하면 `{updatedID: "1", NumOfUpdatedRows: "1", ErrorMessage: ""}`
  * 실패하면 `{updatedID: "-1", NumOfUpdatedRows: "0", ErrorMessage: "내용이 비어있습니다."}`

## work update
* url: /work/{wid}
* method: PUT 
* paramter
```json
{"contents": "빨래하기 - 아이 옷"}
```
* return
  * 성공하면 `{updatedID: "{wid}", NumOfUpdatedRows: "1", ErrorMessage: ""}`
  * 실패하면 `{insertedID: "-1", NumOfUpdatedRows: "0", ErrorMessage: "내용이 비어있습니다."}`

## work delete
* url: /work/{wid}
* method: DELETE 
* 내용: 해당 wid의 work를 delete 처리 한다 => work column에 deleted 가 있고, 거기 값이 1로 바뀐다.
* return
  * 성공하면 `{updatedID: "{wid}", NumOfUpdatedRows: "1", ErrorMessage: ""}`
  * 실패하면 `{insertedID: "-1", NumOfUpdatedRows: "0", ErrorMessage: "내용이 비어있습니다."}`

# Todo today
## todo add
* url: /todo
* method: POST
* parmeter
```json
{"contents": "빨래하기"}
```
* return
  * 성공하면 `{updatedID: "1", NumOfUpdatedRows: "1", ErrorMessage: ""}`
  * 실패하면 `{updatedID: "-1", NumOfUpdatedRows: "0", ErrorMessage: "내용이 비어있습니다."}`

## todo update
* url: /todo/{tid}
* method: PUT 
* paramter
```json
{"contents": "빨래하기 - 아이 옷"}
```
* return
  * 성공하면 `{updatedID: "{tid}", NumOfUpdatedRows: "1", ErrorMessage: ""}`
  * 실패하면 `{insertedID: "-1", NumOfUpdatedRows: "0", ErrorMessage: "내용이 비어있습니다."}`

## todo complete
* url: /todo/complete/{tid}
* method: PUT
* return
  * 성공하면 `{updatedID: "{tid}", NumOfUpdatedRows: "1", ErrorMessage: ""}`
  * 실패하면 `{insertedID: "-1", NumOfUpdatedRows: "0", ErrorMessage: "내용이 비어있습니다."}`

#Pomodoro
## pomodoro finish //각 뽀모도로 끝날 때마다 보내짐
* url: /pomodoro
* method: POST
* parameter
```json
{
    "startTime": "17:00",
    "endTime": "17:25",
    "detailNotes": "issue 9 start",
    "tid" : "1"
}
```
## statistics
* url: /statistics/
* method: GET
* 내용: 오늘 완료한 pomodoro를 차트 형태로 보여준다. // weekly, monthly로 확장 가능 
* return
```json
{
    "date": "20150915",
    "pomodoros": 
    [{
        "startTime": "17:00",
        "endTime": "17:25",
        "detailNotes": "issue 9 start",
        "todo" : "html5 project"
    },
    {
      "startTime" : "17:30",
      "endTime": "17:55",
      "detailNotes": "issue 9 completed",
      "todo" : "html5 project"
    },
    {
        "startTime": "18:00",
        "endTime": "18:25",
        "detailNotes": "",
        "todo" : "DB study"
    }
    ]
}
```



