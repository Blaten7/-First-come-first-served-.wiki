ERD 초기 구상안
<img src="![ERD](https://github.com/Blaten7/image/blob/main/images/FcomeFserve/ERD_1차.png?raw=true)">

📝 초기 데이터 설계
사용자(User) 정보 관리
기본적인 회원 정보(이름, 이메일, 비밀번호) 외에도 배송을 위한 주소, 연락처 정보 포함
프로필 이미지와 자기소개 등 부가적인 사용자 정보도 고려
비밀번호 변경 이력 관리를 위한 pwUpdatedAt 필드 추가
회원 탈퇴 등을 고려하여 생성일(createdAt) 기록
상품(Product) 관리
상품의 기본 정보(이름, 설명, 가격) 관리
재고 수량(stockQuantity)을 통한 재고 관리
상품의 등록일(createdAt)과 수정일(updatedAt)을 통한 이력 관리
가격은 소수점 연산을 고려하여 decimal(10,2) 타입 선택
주문(Order) 시스템
주문번호(orderNum)를 통한 주문 식별
주문 상태(orderStatus)를 통한 주문 진행 상황 관리
총 주문금액(totalAmount) 별도 관리
주문 시각(orderDate) 기록
주문상품(OrderItem) 관리
하나의 주문에 여러 상품을 담을 수 있도록 설계
Order와 Product를 연결하는 중간 테이블 역할
외래키를 통한 관계 설정으로 데이터 정합성 보장
위시리스트(Wishlist) 기능
사용자가 관심 있는 상품을 저장할 수 있는 기능
사용자와 상품 간의 다대다 관계 해소
수량(quantity) 필드를 통해 향후 장바구니 기능으로의 확장 고려
생성 시각(createdAt) 기록으로 위시리스트 추가 이력 관리
향후 고려사항
상품의 카테고리 분류 체계 추가 필요
주문 취소/환불 처리를 위한 상태값 확장
결제 정보 연동을 위한 테이블 추가 검토
상품 이미지 관리를 위한 별도 테이블 고려
