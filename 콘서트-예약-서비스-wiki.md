# 🎶 콘서트 예약 서비스
### Description
- 콘서트 예약 서비스를 구현해 봅니다.
- 대기열 시스템을 구축하고, 예약 서비스는 작업가능한 유저만 수행할 수 있도록 해야합니다.
- 사용자는 좌석예약 시에 미리 충전한 잔액을 이용합니다.
- 좌석 예약 요청시에, 결제가 이루어지지 않더라도 일정 시간동안 다른 유저가 해당 좌석에 접근할 수 없도록 합니다.


## 1. 🚀 [Mile Stone](https://docs.google.com/spreadsheets/d/1jJZc_YVqJ1SafWfYOIfcWVGnFf4oVXORlktkBkntyF0/edit?usp=sharing)
<img width="755" alt="mileStone" src="https://github.com/user-attachments/assets/c7f2c859-b3c7-4aab-9e18-2e62960378e5" />

## 2. 🧠 [BrainStorming](https://miro.com/welcomeonboard/UmFURnZ3YXNZSzZTQ0lET1U0VmdQT0RJY3kybUZINFBSV0I2RzdPeHRoZisrQnZWTHk3K0NQZFd2TlNaR1lpVE9lSmpKMmlmRXQ1Uy9FSStGUm11aU03N0RKNmliZGVZUzQ0cnFxTDZCMVZKRXRtb0FTWUtJcVlEYVY1bEl5QmwhZQ==?share_link_id=616527610231)
<img width="755" alt="brainStorm" src="https://github.com/user-attachments/assets/3d8d426b-b350-4533-ae97-8c82563ab2bf" />

## 3. 🗒️ 시퀀스 다이어그램

#### `유저 대기열 토큰 발급 API`
![concert token drawio](https://github.com/user-attachments/assets/6d0cfdab-1117-4034-a858-64ea6561960d)

#### `예약 가능 날짜 및 좌석 조회 API`
![seat_search drawio](https://github.com/user-attachments/assets/7efac3d2-e999-45eb-abfe-28e4f9fa56c1)

#### `좌석 예약 요청 API`
![seat_5min drawio](https://github.com/user-attachments/assets/2aa5cb01-74f9-4b1d-8b4c-7628f46b8679)

#### `잔액 충전 API`
![charge](https://github.com/user-attachments/assets/b9d5f653-0659-484d-90dd-34df3955bec5)

#### `잔액 조회 API`
![balanceInfo](https://github.com/user-attachments/assets/d4ae3ad9-6634-41e9-9002-30acbbf771df)

#### `결제 API`
![concert_payment](https://github.com/user-attachments/assets/c33420c1-dee3-4ab2-9b88-e9c752119eaa)

#### `결제 내역 조회 API`
![payment_history](https://github.com/user-attachments/assets/331f6d0e-31cf-44df-a084-59be4080505f)

## 4. ✏️ 플로우 차트
![conert-flow-chart drawio](https://github.com/user-attachments/assets/146baf99-ed03-4c25-b5ef-9b5dc8fd91a0)

## 5. ☁️ [ERD 설계](https://dbdiagram.io/d/6768295bfc29fb2b3b183994)
![concert_erd](https://github.com/user-attachments/assets/542ca399-8f46-438e-b14d-4613ec71ceda)


## 6. 📝 [API 명세](https://www.postman.com/yht0827/my-workspace/documentation/bihl1q4/)


