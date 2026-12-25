# Mac 연도별 모델 식별자 (Model Identifier) 상세 정리

macOS, 리눅스, 패처(OCLP 등)에서 기기를 구분할 때 사용하는 타겟 이름입니다. 2022년(M2) 전후로 기존 라인업명(`MacBookPro18,x` 등)에서 **`Mac14,x` ~ `Mac18,x`** 형태로 명명 체계가 변경되었습니다.

> **확인 방법**
> - **터미널:** `sysctl hw.model`
> - **GUI:** ` > 이 Mac에 관하여 > 시스템 리포트 > 하드웨어 > 모델 식별자`

---

## 1. iMac (아이맥)

| 출시 시기 | 모델 식별자 | 화면 크기 / 해상도 | CPU / 그래픽 및 핵심 특징 |
| :--- | :--- | :--- | :--- |
| Mid 2007 | `iMac7,1` | 20" / 24" 일반 화질 | 알루미늄 초기형, Core 2 Duo |
| Early 2008 | `iMac8,1` | 20" / 24" 일반 화질 | 알루미늄 초기형, Core 2 Duo |
| Mid 2010 | `iMac11,3` | 27" QHD | 1세대 인텔 Core i3/i5/i7, ATI 외장 그래픽 |
| Mid 2011 | `iMac12,1` | 21.5" FHD | 2세대 인텔 샌디브릿지, AMD 외장 그래픽 |
| Late 2013 | `iMac14,1` | 21.5" FHD | 4세대 하스웰, 인텔 내장 그래픽 (슬림형) |
| Mid 2014 | `iMac14,4` | 21.5" FHD | 4세대 하스웰 듀얼코어, 보급형 |
| Late 2014 | `iMac15,1` | 27" 5K (Retina) | 4세대 하스웰, AMD 외장 그래픽 (최초 5K) |
| Mid 2015 | `iMac15,1` | 27" 5K (Retina) | 4세대 하스웰, AMD 외장 그래픽 (구형 CPU 리프레시) |
| Late 2015 | `iMac16,1` | 21.5" FHD (일반 화질) | 5세대 브로드웰, 인텔 내장 그래픽 (보급형) |
| Late 2015 | `iMac16,2` | 21.5" 4K (Retina) | 5세대 브로드웰, 인텔 내장 그래픽 (고화질) |
| Late 2015 | `iMac17,1` | 27" 5K (Retina) | 6세대 스카이레이크, AMD 외장 그래픽 |
| Mid 2017 | `iMac18,1` | 21.5" FHD (일반 화질) | 7세대 카비레이크, 인텔 내장 그래픽 |
| Mid 2017 | `iMac18,2` | 21.5" 4K (Retina) | 7세대 카비레이크, AMD 외장 그래픽 |
| Mid 2017 | `iMac18,3` | 27" 5K (Retina) | 7세대 카비레이크, AMD 외장 그래픽 |
| Early 2019 | `iMac19,2` | 21.5" 4K (Retina) | 8세대 커피레이크, AMD 외장 그래픽 |
| Early 2019 | `iMac19,1` | 27" 5K (Retina) | 8/9세대 커피레이크, AMD 외장 그래픽 |
| Mid 2020 | `iMac20,1` | 27" 5K (Retina) | 10세대 코멧레이크, Radeon Pro 5300/5500 XT (마지막 인텔) |
| Mid 2020 | `iMac20,2` | 27" 5K (Retina) | 10세대 코멧레이크, Radeon Pro 5700/5700 XT (고성능형) |
| 2021 | `iMac21,2` | 24" 4.5K (Retina) | Apple M1 (썬더볼트 2포트 보급형) |
| 2021 | `iMac21,1` | 24" 4.5K (Retina) | Apple M1 (4포트, 기가비트 이더넷 포함) |
| 2023 | `Mac15,4` | 24" 4.5K (Retina) | Apple M3 (2포트) |
| 2023 | `Mac15,5` | 24" 4.5K (Retina) | Apple M3 (4포트) |
| 2024 | `Mac16,2` | 24" 4.5K (Retina) | Apple M4 (2포트) |
| 2024 | `Mac16,3` | 24" 4.5K (Retina) | Apple M4 (4포트) |
| 2026 | `Mac18,2` | 24" 4.5K (Retina) | Apple M6 (2포트 / 4포트) |

---

## 2. MacBook Pro (맥북 프로)

| 출시 시기 | 모델 식별자 | 화면 크기 | CPU / 그래픽 및 핵심 특징 |
| :--- | :--- | :--- | :--- |
| Late 2013 | `MacBookPro11,1` | 13" Retina | 4세대 하스웰, 인텔 Iris 내장 그래픽 |
| Late 2013 | `MacBookPro11,2` | 15" Retina | 4세대 하스웰, 인텔 Iris Pro 내장 그래픽만 탑재 |
| Late 2013 | `MacBookPro11,3` | 15" Retina | 4세대 하스웰, NVIDIA GT 750M 외장 그래픽 탑재 |
| Mid 2014 | `MacBookPro11,2` | 15" Retina | 4세대 하스웰, 인텔 Iris Pro 내장 그래픽만 탑재 |
| Mid 2014 | `MacBookPro11,3` | 15" Retina | 4세대 하스웰, NVIDIA GT 750M 외장 그래픽 탑재 |
| Mid 2018 | `MacBookPro15,1` | 15" Touch Bar | 8/9세대 인텔, AMD 외장 그래픽 (2019년형 포함) |
| Mid 2018 | `MacBookPro15,2` | 13" Touch Bar | 8세대 인텔, 썬더볼트3 4포트 (2019년형 포함) |
| Mid 2019 | `MacBookPro15,3` | 15" Touch Bar | 9세대 인텔, AMD Vega 외장 그래픽 |
| Mid 2019 | `MacBookPro15,4` | 13" Touch Bar | 8세대 인텔, 썬더볼트3 2포트 보급형 |
| Late 2021 | `MacBookPro18,3` | 14" Liquid Retina XDR | Apple M1 Pro (노치 디자인, MagSafe 복귀) |
| Late 2021 | `MacBookPro18,4` | 14" Liquid Retina XDR | Apple M1 Max (노치 디자인, MagSafe 복귀) |
| Early 2023 | `Mac14,5` | 14" Liquid Retina XDR | Apple M2 Pro |
| Early 2023 | `Mac14,9` | 14" Liquid Retina XDR | Apple M2 Max |
| Nov 2023 | `Mac15,3` | 14" Liquid Retina XDR | Apple M3 (기본형) |
| Nov 2023 | `Mac15,6` | 14" Liquid Retina XDR | Apple M3 Pro |
| Nov 2023 | `Mac15,8` | 14" Liquid Retina XDR | Apple M3 Max |
| Nov 2023 | `Mac15,10` | 14" Liquid Retina XDR | Apple M3 Max (고성능 구성) |
| Late 2024 | `Mac16,1` | 14" Liquid Retina XDR | Apple M4 (기본형) |
| Late 2024 | `Mac16,6` | 14" Liquid Retina XDR | Apple M4 Pro |
| Late 2024 | `Mac16,8` | 14" Liquid Retina XDR | Apple M4 Max |
| 2025–2026 | `Mac17,2` | 14" Liquid Retina XDR | Apple M5 |
| 2025–2026 | `Mac17,7` | 14" Liquid Retina XDR | Apple M5 Pro |
| 2025–2026 | `Mac17,9` | 14" Liquid Retina XDR | Apple M5 Max |
| 2025–2026 | `Mac17,11` | 14" Liquid Retina XDR | Apple M5 Pro / Max (세부 구성) |
| 2025–2026 | `Mac17,13` | 14" Liquid Retina XDR | Apple M5 Pro / Max (세부 구성) |
| 2026 | `Mac18,1` | 14" | Apple M6 |

---

## 3. MacBook Air (맥북 에어)

| 출시 시기 | 모델 식별자 | 화면 크기 / 해상도 | CPU 및 핵심 특징 |
| :--- | :--- | :--- | :--- |
| Early 2008 | `MacBookAir1,1` | 13" 일반 화질 | 초대 맥북 에어, 인텔 Core 2 Duo |
| Late 2008 / 2009 | `MacBookAir2,1` | 13" 일반 화질 | NVIDIA 9400M 그래픽 적용 |
| Late 2010 | `MacBookAir3,1` | 11" 일반 화질 | 최초 11인치, 플래시 저장장치 기본화 |
| Late 2010 | `MacBookAir3,2` | 13" 일반 화질 | 웨지 디자인 개편 |
| Mid 2011 | `MacBookAir4,1` | 11" 일반 화질 | 2세대 샌디브릿지, 키보드 백라이트 부활 |
| Mid 2011 | `MacBookAir4,2` | 13" 일반 화질 | 2세대 샌디브릿지, 썬더볼트 포트 도입 |
| Mid 2012 | `MacBookAir5,1` | 11" 일반 화질 | 3세대 아이비브릿지, USB 3.0 지원 |
| Mid 2012 | `MacBookAir5,2` | 13" 일반 화질 | 3세대 아이비브릿지, MagSafe 2 적용 |
| Mid 2013 / 2014 | `MacBookAir6,1` | 11" 일반 화질 | 4세대 하스웰, 배터리 타임 대폭 향상 |
| Mid 2013 / 2014 | `MacBookAir6,2` | 13" 일반 화질 | 4세대 하스웰, 배터리 타임 대폭 향상 |
| Early 2015 / 2017 | `MacBookAir7,2` | 13" 일반 화질 | 5세대 브로드웰, 마지막 빛나는 사과 로고 |
| Late 2018 | `MacBookAir8,1` | 13" Retina | 8세대 인텔, 레티나 디스플레이·터치ID 최초 도입 |
| Mid 2019 | `MacBookAir8,2` | 13" Retina | 8세대 인텔, True Tone 지원 추가 |
| Early 2020 | `MacBookAir9,1` | 13" Retina | 10세대 인텔, 가위식 키보드 변경 (마지막 인텔) |
| Late 2020 | `MacBookAir10,1` | 13" Retina | Apple M1 (팬리스 설계 시작) |
| Mid 2022 | `Mac14,2` | 13.6" Liquid Retina | Apple M2 (디자인 풀체인지, 노치·MagSafe 3) |
| Mid 2023 | `Mac14,15` | 15.3" Liquid Retina | Apple M2 (최초 15인치 에어) |
| Early 2024 | `Mac15,12` | 13.6" Liquid Retina | Apple M3 |
| Early 2024 | `Mac15,13` | 15.3" Liquid Retina | Apple M3 |
| 2025 | `Mac16,12` | 13.6" Liquid Retina | Apple M4 |
| 2025 | `Mac16,13` | 15.3" Liquid Retina | Apple M4 |
| 2026 | `Mac17,3` | 13.6" Liquid Retina | Apple M5 |
| 2026 | `Mac17,4` | 15.3" Liquid Retina | Apple M5 |

---

## 4. Mac mini (맥 미니)

| 출시 시기 | 모델 식별자 | CPU / 핵심 특징 |
| :--- | :--- | :--- |
| 2005 | `PowerMac10,1` | PowerPC G4 (초대 맥 미니) |
| Late 2005 | `PowerMac10,2` | PowerPC G4 (마이너 업그레이드) |
| Early 2006 | `Macmini1,1` | 인텔 Core Solo / Duo (최초 인텔 맥 미니) |
| Mid 2007 | `Macmini2,1` | 인텔 Core 2 Duo |
| Early / Late 2009 | `Macmini3,1` | 인텔 Core 2 Duo, NVIDIA 9400M 그래픽 |
| Mid 2010 | `Macmini4,1` | 알루미늄 유니바디 디자인 변경, HDMI 포트 추가 |
| Mid 2011 | `Macmini5,1` | 2세대 샌디브릿지 i5 (내장 그래픽, ODD 제거) |
| Mid 2011 | `Macmini5,2` | 2세대 샌디브릿지 i5/i7 (AMD 외장 그래픽) |
| Mid 2011 | `Macmini5,3` | 2세대 샌디브릿지 쿼드코어 i7 (서버 모델) |
| Late 2012 | `Macmini6,1` | 3세대 아이비브릿지 듀얼코어 i5 |
| Late 2012 | `Macmini6,2` | 3세대 아이비브릿지 쿼드코어 i7 (일반/서버) |
| Late 2014 | `Macmini7,1` | 4세대 하스웰 (램 온보드 납땜, 업그레이드 불가) |
| Late 2018 | `Macmini8,1` | 8세대 커피레이크, 스페이스 그레이 색상 (마지막 인텔) |
| Late 2020 | `Macmini9,1` | Apple M1 (실버 색상 복귀) |
| Early 2023 | `Mac14,3` | Apple M2 |
| Early 2023 | `Mac14,12` | Apple M2 Pro (썬더볼트4 4포트) |
| Late 2024 | `Mac16,10` | Apple M4 (초소형 폼팩터 리디자인) |
| Late 2024 | `Mac16,11` | Apple M4 Pro |
| 2026 | `Mac17,16` | Apple M5 Pro |
| 2026 | `Mac18,5` | Apple M6 |

---

## 5. Mac Studio (맥 스튜디오)

| 세대 | 모델 식별자 | CPU / 핵심 특징 |
| :--- | :--- | :--- |
| 1세대 (2022) | `Mac13,1` | Apple M1 Max |
| 1세대 (2022) | `Mac13,2` | Apple M1 Ultra |
| 2세대 (2023) | `Mac14,13` | Apple M2 Max |
| 2세대 (2023) | `Mac14,14` | Apple M2 Ultra |
| 3세대 (2025) | `Mac15,14` | Apple M3 Ultra |
| 3세대 (2025) | `Mac16,9` | Apple M4 Max |
| 4세대 (2026) | `Mac17,14` | Apple M5 Max |
| 4세대 (2026) | `Mac17,15` | Apple M5 Ultra |

---

## 참고 사항

- **Mac Pro (맥 프로):** 2006~2026년 전체 모델 식별자는 EveryMac의 `All Mac Pro By Model Identifier` 인덱스에서 연도 및 CPU/GPU 구성별로 세부 대조하는 것이 가장 정확합니다.
- **세부 번호 구분:** 같은 연도 모델이라도 화면 크기, 외장 GPU 유무, 포트 수에 따라 쉼표 뒤 숫자(`,1`, `,2`, `,3`)가 달라집니다.
