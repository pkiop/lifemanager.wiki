(identityValue 관련 코드는 cognito 등록된 유저 관련 코드)

1. context.arguments.date 로 인자이름이 date인 값을 가져올 수 있다.
2. expression으로 :date와 #date를 지정 후 비교대상을 작성한다.

예시
```ts
#set( $identityValue = $ctx.identity.username )
#set( $selectedDate = $context.arguments.date )
#set( $ScanRequest = {
"version": "2018-05-29",
  "operation": "Scan",
  "filter": {
    "expression": "#owner = :owner",
    "expressionValues": {
      ":owner": { "S": $identityValue }
    },
    "expressionNames": {
      "#owner": "owner"
    },
  
    "expression": "#date = :date",
    "expressionValues": {
      ":date": { "S": $selectedDate }
    },
    "expressionNames": {
      "#date": "date"
    }
  }
} )
$util.toJson($ScanRequest)
```