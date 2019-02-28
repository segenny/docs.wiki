
### SMS API
| 기본정보 |     /sms/{client_id}      	|  
|---	|---	|
| 호출 URL 	|  https://api.apistore.co.kr/ppurio/{apiVersion}/message/sms/{client_id}	| 

### SMS Request Parameter
| **Element** | **Type** | **Description** |
| --- | --- | --- |
| send_phone| String | 등록된 발신자 전화번호(&quot;-&quot;제외/숫자만 입력)&quot;01012345678&quot; |
| dest_phone | String | 수신자 전화번호(동보 발송 시 콤마&quot;,&quot;구분자사용) (&quot;-&quot;제외)&quot;01012345678&quot; |
| msg_body | String | 메시지의 내용(90byte 미만) **- 90byte가 넘을 경우 LMS로 자동 변환**  **발송** |
| send_time <br> _optional_  | String | 발송시간(없을 경우 즉시발송)&quot;20130529171111&quot;(2013-05-29-17:11:11) |
| send_name <br>_optional_ | String | 발신자 이름(32byte 미만) |
| dest_name <br>_optional_ | String | 수신자 이름(32byte 미만) |
| smsExcel  <br>_optional_ | multipart/form-data | 대량 전송 할 경우 엑셀파일에 파라미터 데이터 입력하여 보냄(필드구성 : 발송시간|수신자번호|수신자이름|발신자번호|발신자이름|제목|내용) |

**반환값**
```json
{
    "result_code":"200",
    "cmid":"2019022810462333315302,",
    "resultMessage":"OK"
}
```


