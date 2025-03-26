# 🛠️ Trouble Shooting: DTO 변환 시 null 값 및 트랜잭션 설정 문제
## 1. 문제 상황
상품 생성 요청 시 hubId가 null로 처리되고, 데이터가 DB에 저장되지 않는 현상이 발생.
또한 서비스 메서드에 @Transactional(readOnly = true)가 설정되어 있어 쓰기 작업이 무시되고 있었음.
## 2. 원인 분석
- **트랜잭션 설정 문제** :
서비스 메서드에 @Transactional(readOnly = true)가 적용되어 있었음
해당 설정은 쓰기 작업을 허용하지 않음 → DB 저장이 되지 않는 원인
- **DTO 변환 누락** :
요청 DTO에서 hubId는 전달되고 있었지만
ProductDtoMapper.convertToCreateInternalDto() 메서드 내부에서 hubId 필드 매핑이 누락되어 있었음.<br>
이로 인해 실제 Entity 변환 시 hubId 값이 null로 설정됨
## 3. 해결 방법
- 트랜잭션 설정 수정
상품 생성 메서드에 @Transactional 어노테이션을 기본 설정으로 변경
- DTO 매핑 로직 보완
DTO → Internal DTO 변환 시 누락된 hubId 필드를 명시적으로 설정

## 4. 적용 결과
- 요청 DTO에 포함된 hubId가 정상적으로 Entity에 매핑되어 DB에 저장됨

- 상품 생성 시 더 이상 null 값으로 인해 오류 발생하지 않음

- 트랜잭션 설정 오류도 함께 해결되어 정상적으로 DB 변경 가능