숫자야구게임

정답 : 123
answer : 345 // 1 ball 2 out
answer : 145 // 1 strike 2 out
answer : 132 // 1 strike 2 ball
answer : 123 // 3 strike
답변은 최대 10번까지만 할 수 있다
답변 횟수가 최대치를 넘거나, 정답을 맞추는 경우 게임이 종료된걸로 한다

POST /game/start
// room id가 발급되고, 중복되지 않는 1-9 사이의 세 숫자가 정답으로 저장이 되어있어야 함
response
{
    "success": true,
    "data": {
        "roomId": 123
    }
}

POST /game/123/answer
request
{    
    "answer": "345"
}
response
{ 
    "success": true,
    "data": {
        "correct": true, // false
        "remainingCount": 8,
        "strike": 3,
        "ball": 0,
        "out": 0
    }
}
// game이 종료 됐을 시에 답변을 하는 경우
resopnse
{
    "success": false,
    "data": null,
    "error": {
        "code": "CLOSED_GAME",
        "message": ""
    }
}

GET /game/123
response
{
    "success": true,
    "data": {
        "remainingCount": 8,
        "answerCount": 2
    }
}

GET /game/123/history
response
{    
    "success": true,
    "data": {
        histories: [
            {
                "answer": "123",
                "result": {
                    "strike": 0,
                    "ball": 0,
                    "out": 3
                }
            },
            {
                "answer": "456",
                "result": {
                    "strike": 0,
                    "ball": 2,
                    "out": 1
                }
            }
        ]
    }
}
