
##  대용량SMS서비스 API

### 범위(Scope)
- 본 규격서는 HTTP 프로토콜을 기반으로 작성되었습니다.
- 본 규격서는 Message 전송에 대한 규격을 정의하고 있습니다.

### API 목록
| **종류** | **API** | **기능** |
| --- | --- | --- |
| URL| http://api.apistore.co.kr/ppurio |  |
| SMS | {URL}+/1/message/**sms**/{client_id} | SMS 전송 기능 |
| LMS | {URL}+/1/message/**lms**/{client_id} | LMS 전송 기능 |
| MMS | {URL}+/1/message/**mms**/{client_id} | MMS 전송 기능 |
| Report | {URL}+/1/message/**report**/{client_id} | Report 조회 기능 |
| 잔액조회 | {URL}+/1/message/balance/{client_id}/{balance_date} | 잔액조회 |
| 충전금액 조회 서비스| {URL}+/1/message/deposit_date/{client_id} | 잔액조회 |
| 발신번호등록 | {URL}+/2/sendnumber/save/{client_id} | 발신번호 등록/인증 |
| 발신번호조회 | {URL}+/2/sendnumber/list/{client_id} | 등록한 발신번호 리스트 조회 기능 |

### API 사용 시 필요 사항
- {client\_id} 는 API스토어에 가입한 후 해당 API를 사용(구매) 신청한 ID.
- {apiVersion} : 1 (발신번호 인증 시 2)
- {type}: 등록-save, 조회-list

```
MS0xMzY1NjY2MTAyNDk0LTA2MWE4ZDgyLTZhZmMtNGU5OS05YThkLTgyNmFmYzVlOTkzZQ== 
```

### API 공통헤더

```
Content-Type:application/x-www-form-urlencoded; charset=UTF-8
x-waple-authorization:MS0xMzY1NjY2MTAyDk0LTA2MWE4ZDgyLTZhZmMtNGU5OS05YThkLTgyNmFmYzVlOTkzZQ==
```
### API 주의사항
EUC-KR에 포함되지 않은 문자는 발송되지 않습니다. 
- API 호출환경이 UTF-8인 경우 Apistore는 euc-kr로 변경 후 통신사에 보냅니다.
- UTF-8은 EUC-KR보다 더 많은 문자를 생성할 수 있으므로, EUC-KR 변환시 실패 할 수 있습니다.
- 예) 뷃,


### SMS API
| 기본정보 |     /sms/{client_id}      	|  
|---	|---	|
| 호출 URL 	|  https://api.apistore.co.kr/ppurio/{apiVersion}/message/sms/{client_id}	| 



| 기본정보 | /sms/{client_id} |
| --- | --- |
| 호출 URL | dsf |


### SMS Request Parameter
| **Element** | **Type** | **Optional** | **Description** |
| --- | --- | --- | --- |
| send\_phone | String | No | 등록된 발신자 전화번호(&quot;-&quot;제외/숫자만 입력)&quot;01012345678&quot; |
| dest\_phone | String | No | 수신자 전화번호(동보 발송 시 콤마&quot;,&quot;구분자사용) (&quot;-&quot;제외)&quot;01012345678&quot; |
| msg\_body | String | No | 메시지의 내용(90byte 미만) **- 90byte가 넘을 경우 LMS로 자동 변환**  **발송** |
| send\_time | String | Yes | 발송시간(없을 경우 즉시발송)&quot;20130529171111&quot;(2013-05-29-17:11:11) |
| send\_name | String | Yes | 발신자 이름(32byte 미만) |
| dest\_name | String | Yes | 수신자 이름(32byte 미만) |
| smsExcel | multipart/form-data | Yes | 대량 전송 할 경우 엑셀파일에 파라미터 데이터 입력하여 보냄(필드구성 : 발송시간|수신자번호|수신자이름|발신자번호|발신자이름|제목|내용) |

**반환값**
```json
{
    "result_code":"200",
    "cmid":"2019022810462333315302,",
    "resultMessage":"OK"
}
```


