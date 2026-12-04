# GiveChain V2

**Ethereum 기반 ETH·ERC-20 토큰 기부 DApp**

GiveChain은 스마트 컨트랙트를 활용하여 기부 캠페인의 생성, 기부, 마감, 환불 및 출금 과정을 블록체인에 기록하는 탈중앙화 기부 애플리케이션입니다.

블록체인 프로그래밍 수업의 CH10·CH11 실습을 기반으로 개발했으며, 스마트 컨트랙트 기능뿐 아니라 사용자 경험(UI/UX) 개선까지 구현했습니다.

## 1. 주요 기능

### 스마트 컨트랙트
- ETH 및 ERC-20 GVT 토큰 기부 지원
- 기부 캠페인 생성 및 조회
- 목표 달성 여부에 따른 캠페인 마감
- 성공한 캠페인의 수혜자 출금
- 실패한 캠페인의 기부자 환불
- 중복 환불 및 권한 없는 출금 방지
- 이벤트를 통한 블록체인 거래 기록

### CH11 UI/UX 개선
- MetaMask 지갑 연결 및 네트워크 확인
- ETH·GVT 잔액과 GVT Allowance 표시
- 캠페인 카드형 레이아웃
- 자산 종류 및 캠페인 상태 배지
- 목표 달성률 Progress Bar
- 사용자 역할에 따른 버튼 표시
- GVT Approve → Donate 자동 전환
- 4단계 Transaction Stepper
- 사용자 친화적인 한국어 오류 메시지
- Loading 및 Empty State
- On-chain Activity Timeline
- Tx Hash 조회 및 복사
- 반응형 웹 레이아웃

## 2. 기술 스택

| 구분 | 기술 |
|---|---|
| Smart Contract | Solidity |
| Blockchain Development | Hardhat |
| Frontend | HTML, CSS, JavaScript |
| Blockchain Interaction | ethers.js v6 |
| Wallet | MetaMask |
| Token | ERC-20 GVT |
| Test Framework | Mocha, Hardhat |
| Version Control | Git, GitHub |
| Static Hosting | GitHub Pages |

## 3. 프로젝트 구조

```text
Givechain/
├── contracts/
│   ├── GiveChainV2.sol
│   └── GiveTokenV2.sol
├── scripts/
│   ├── deployV2.ts
│   ├── chargeGVT.ts
│   └── scenarioV2.ts
├── test/
│   └── GiveChainV2.ts
├── givechain-app.html
├── givechain-app.ch10-complete.html
├── hardhat.config.ts
├── package.json
└── README.md
```

## 4. 실행 환경

현재 DApp은 Hardhat 로컬 블록체인
(Chain ID: 31338)에서 테스트되었습니다.

### 4.1 의존성 설치

```bash
npm install
```

### 4.2 Hardhat 테스트 실행

```bash
npx hardhat test
```

### 4.3 로컬 블록체인 실행

별도 터미널에서 다음 명령어를 실행합니다.

```bash
npx hardhat node --network hardhatMainnet
```

### 4.4 스마트 컨트랙트 배포

배포 스크립트를 사용합니다.

```bash
npx hardhat run scripts/deployV2.ts --network localhost
```

배포 후 출력되는 `GiveTokenV2`와 `GiveChainV2` 주소를 확인합니다.

`givechain-app.html`에는 로컬 테스트에서 사용한 컨트랙트 주소가 설정되어 있습니다.

Hardhat 노드를 새로 실행하거나 컨트랙트를 다시 배포한 경우, 다음 JavaScript 상수를 실제 배포 주소에 맞게 수정해야 합니다.

- `TOKEN_ADDRESS`: GiveTokenV2 배포 주소
- `GIVECHAIN_ADDRESS`: GiveChainV2 배포 주소

또한 MetaMask에서 다음 네트워크를 사용합니다.

| 설정 | 값 |
|---|---|
| Network Name | GiveChain Local |
| RPC URL | http://127.0.0.1:8545 |
| Chain ID | 31338 |
| Currency Symbol | ETH |

**주의:** GitHub Pages는 정적 웹사이트만 제공합니다. 실제 블록체인 거래를 테스트하려면 로컬 Hardhat 노드가 실행 중이어야 하며, 지갑에서도 해당 RPC에 접속할 수 있어야 합니다.

### 4.5 웹페이지 실행

다른 터미널에서 다음 명령어를 실행합니다.

```bash
python3 -m http.server 5500
```

브라우저에서 접속합니다.

http://localhost:5500/givechain-app.html

MetaMask에 로컬 네트워크를 설정한 뒤 지갑을 연결합니다.

## 5. 주요 사용 흐름

### GVT 기부

1. 캠페인 생성
2. 기부자 계정 연결
3. GVT 잔액 및 Allowance 확인
4. Approve GVT 실행
5. Donate GVT 실행
6. 캠페인 모금액 및 진행률 확인
7. On-chain Activity에서 기부 이벤트 확인

### 캠페인 성공

1. 목표 금액 이상 모금
2. 캠페인 마감
3. SUCCESS 상태 확인
4. 수혜자 계정으로 Withdraw 실행

### 캠페인 실패

1. 목표 금액 미달
2. 캠페인 마감
3. FAILED 상태 확인
4. 기부자 계정으로 Refund 실행

## 6. 테스트 결과

Hardhat 스마트 컨트랙트 테스트:

**17 passing**

주요 검증 항목:
- 캠페인 생성 및 기부
- 기부 금액 누적
- 독립적인 캠페인 관리
- 실패 캠페인 환불
- 중복 환불 방지
- 권한 없는 출금 방지
- 재진입 공격 방지
- ERC-20 Approve 및 GVT 기부
- ETH 기부 기록
- Donated 이벤트 발생

JavaScript 문법 검사도 통과했습니다.

## 7. On-chain Activity

다음 스마트 컨트랙트 이벤트를 조회합니다.

- CampaignCreated
- Donated
- CampaignFinalized
- Withdrawn
- Refunded
- BeneficiaryChanged

최신 이벤트부터 표시하며, 트랜잭션 해시를 복사할 수 있습니다.

## 8. 실행 시 유의사항

이 프로젝트는 Hardhat 로컬 블록체인에서 구현 및 검증되었습니다.

GitHub Pages는 정적 웹페이지를 제공하지만, 로컬 Hardhat 네트워크에 자동으로 연결해 주지는 않습니다.

따라서 다른 컴퓨터에서 실제 트랜잭션을 실행하려면 로컬 노드 실행, 컨트랙트 배포 및 MetaMask 네트워크 설정이 필요합니다.

Sepolia Explorer 실제 연결과 모바일 실기기 검증은 완료된 항목으로 주장하지 않습니다.

## 9. 프로젝트 링크

- GitHub: https://github.com/Kaia-nyoung/Givechain
- Web DApp: https://kaia-nyoung.github.io/Givechain/givechain-app.html

## 10. 개발 목적

스마트 컨트랙트의 상태와 블록체인 거래 데이터를 사용자가 이해하기 쉬운 인터페이스로 제공하고, 안전하고 직관적인 기부 경험을 구현하는 것을 목표로 합니다.
