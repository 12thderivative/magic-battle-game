# 아케인 듀얼

나만의 캐릭터로 겨루는 실시간 1:1 마법 결투 웹게임.
빌드 과정이 없는 정적 사이트라서 폴더 그대로 Vercel에 올리면 됩니다.

## 폴더 구성

- `index.html` — 게임 전체
- `tex/` — 경기장 텍스처 12장
- `characters/` — 공유 캐릭터 7종
- `vercel.json` — 캐릭터·텍스처 파일 캐시 설정

## Vercel에 올리기 (아이패드에서도 가능)

1. github.com에서 새 저장소(New repository)를 만듭니다. 공개(Public)여도 괜찮습니다.
2. 저장소 화면의 **Add file → Upload files**에서 이 폴더의 파일을 모두 올립니다.
   폴더 구조(`tex/`, `characters/`)를 그대로 유지하세요.
   GitHub 웹 업로드는 파일 하나당 25MB까지인데, 가장 큰 캐릭터 파일이 약 20MB라 문제없습니다.
3. vercel.com에 GitHub 계정으로 로그인한 뒤 **Add New → Project**에서 방금 만든 저장소를 고릅니다.
4. Framework Preset은 **Other**로 두고, 빌드 설정은 비워 둔 채 **Deploy**를 누릅니다.
5. 생성된 주소(예: `https://arcane-duel.vercel.app`)를 친구에게 보내면 바로 함께 할 수 있습니다.

## 온라인 대결

- 두 사람이 같은 방 코드를 입력하면 연결됩니다. 먼저 들어온 사람이 방장이 되고, 경기장도 방장 선택을 따릅니다.
- 연결은 PeerJS(WebRTC)로 두 브라우저가 직접 주고받는 P2P 방식입니다.
  처음 서로를 찾을 때만 PeerJS 무료 공개 서버(0.peerjs.com)를 거칩니다.
- 일부 회사·학교 네트워크나 휴대폰 데이터망(엄격한 NAT)에서는 P2P 연결이 막힐 수 있습니다.
  그럴 때는 다른 와이파이로 시도해 보세요.

## 외부에서 불러오는 것

- three.js, three-vrm, PeerJS — cdn.jsdelivr.net
- 경기장 하늘 조명 HDRI — @pmndrs/assets (Poly Haven, CC0), cdn.jsdelivr.net
- 글꼴 — Google Fonts (Black Han Sans, Noto Sans KR)

## 캐릭터 라이선스

| 파일 | 이름 | 제작 | 조건 |
|---|---|---|---|
| aria.vrm | 아리아 | pixiv Inc. (three-vrm 샘플) | 재배포·폭력 표현 허용, 크레딧 불필요 |
| luna.vrm | 루나 | xenoaisam, Vormix_Sv | 비상업 이용만, 크레딧 표기 필요(게임 메뉴에 표기됨) |
| ciel.vrm | 시엘 | VRoid Project (Sendagaya Shino) | CC0 |
| haru.vrm | 하루 | VRoid Project (Sendagaya Shibu) | CC0 |
| noa.vrm | 노아 | VRoid Project (Darkness Shibu) | CC0 |
| leon.vrm | 레온 | VRoid Project (Sakurada Fumiriya) | CC0 |
| kai.vrm | 카이 | VRoid Project (HairSample_Male) | CC0 |

루나 모델은 비상업 조건이므로, 게임에 광고나 결제를 넣는다면 루나를 빼야 합니다.
경기장 텍스처(`tex/`)는 이 게임용으로 새로 만든 것입니다.
