# Mac OS 여러 버전 설치 이미지 만들기 (IMac 2013 기준)

- USB 드라이브 2개를 준비한다
- 버전별 OS 용 USB 드라이브 : 용량이 최소 128 기가 이상이어야 한다.
- EFI 부팅용 설치용 USB 드라이브 : 1 GB 이상이면 됨.

## [OpenCore Lagacy Patcher 다운로드하기](https://github.com/dortania/OpenCore-Legacy-Patcher/releases)

## 맥 OS 다운로드하기

```text
패키지 파일 다운르드 후 실행하여 응용프로그램으로 등록만 한다.. 실제 설치는 하지 말것
카탈리니(20.25.8) 은 직접 다운로드 주소가 없어서 앱스토어에서 MacOS 설치쪽 찾아서 카탈리나만 다운로드를 한다.
```

#### 직접 다운로드하기
- 다운로드후 dmg, pkg 인 경우 실행해서 설치를 한다.
  
[새로운 버전 나오면 참고 사이트](https://kimsungjin.tistory.com/184)
- Catalina 10.15.7 (19H15))
  - [App Store 다운로드](https://apps.apple.com/kr/app/macos-catalina/id1466841314?mt=12)
- [Big Sur 11.7.11 20G1443) / 2026-02-02 다운로드](https://swcdn.apple.com/content/downloads/10/18/047-32248-A_Y7S9K47C9M/rqg3zuwb6dkofsdilmz22awvxtq2sxwr15/InstallAssistant.pkg)
  - [App Store 다운로드](https://apps.apple.com/kr/app/macos-big-sur/id1526878132?mt=12)
- [Monterey 12.7.6 ( 21H1320 ) 다운로드](https://swcdn.apple.com/content/downloads/24/16/062-40406-A_LQ4WW26M04/j7bl9ygay5prezturwh72ai10fvseh2uhw/InstallAssistant.pkg)
  - [App Store 다운로드](https://apps.apple.com/kr/app/macos-monterey/id1576738294?mt=12)
- [Ventura 13.7.8 (22H730) 다운로드](https://swcdn.apple.com/content/downloads/09/46/093-22004-A_QNZEDC334I/phigx2zvoggml6sh79my4y51fnvgy8hix4/InstallAssistant.pkg)
  - [App Store 다운로드](https://apps.apple.com/kr/app/macos-ventura/id1638787999?mt=12)
- [Sonoma 14.8.10 ( 23J643) / 2026-12-21 다운로드1](https://swcdn.apple.com/content/downloads/57/63/142-25748-A_9TJ4EWAV9X/kai6jx18zkb0vhaxe8wss69i17hx7furqv/InstallAssistant.pkg)
  - [App Store 다운로드](https://apps.apple.com/kr/app/macos-sonoma/id6450717509?mt=12)
- [Sequoia 15.8.5 ( 24H350 ) / 2026-12-21 다운로드](https://swcdn.apple.com/content/downloads/22/47/142-82567-A_VLNBW2YORC/8j0gj24j4tvu2yj5flu5uw1989rs4i4yjc/InstallAssistant.pkg)
  - [App Store 다운로드](https://apps.apple.com/kr/app/macos-sequoia/id6596773750?mt=12)
- [Tahoe 26.7.5 ( 25G450 ) / 2026-12-21 다운로드](https://swcdn.apple.com/content/downloads/56/25/142-76409-A_12GDBACTIY/h1z8je5npxmtjlll9qr3pnc4gsm5b6dnmf/InstallAssistant.pkg)
- [Golden Gate 27.3.1 ( 26C91 ) / 2026-12-21 다운로드](https://swcdn.apple.com/content/downloads/33/00/142-85179-A_BI2UYQKGIR/5bgv9y58t2u9sspnqybpcwqutkyzysmlb1/InstallAssistant.pkg)


---

## usb 드라이브 파티션 나누기할때

```text
disk3 <--  이거 확인하고 해야 한다... disk3 이 아닐수도 있다.
디스크 유틸리티앱에서 확인하거나
터미널에서 확인할 경우
  -> diskutil list 로 disk 번호 확인할것
```

```bash
diskutil list
```

- 디스크 번호3일때 (disk3)
- 파티션을 모두 지우고 하나의 파티션으로 생성한다.
```sh
diskutil eraseDisk JHFS+ USB_TEMP GPT disk3
```

```text
Catalina 설치 파일 용량이 8.26G 라서 9,5G 용량으로 파티션 생성. 실제 생성한 설치 이미지 사이즈는 8.32G 이므로 약 1G 여유 있음.
Big Sur 설치 파일 용량이 12.45G 라서 14.5G 용량으로 파티션 생섬. 실제 생성한 설치 이미지 사이즈는 13.18GB 이므로 1.3G 여유 있음.
Monterey 설치 파일 용량이 12.45G 임. 15G 용량으로 파티션 생섬. 실제 생성한 설치 이미지 사이즈는 13.66GB 이므로 1.2GB 여유 있음.
Ventura 설치 파일 용량이 12.24G 라서 15G 용량으로 파티션 생섬. 실제 생선한 설치 이미지 사이즈는 13.50GB 이므로 1.37GB 여유 있음.
Sonoma 설치 파일 용량이 13.7G 라서 16.5G 용량으로 파티션 생섬. 실제 생성한 설치 이미지 사이즈는 15.04GB 이므로 1.3GB 여유 있음.
Sequoia 설치 파일 용량이 15.71G 라서 18.5G 용량으로 파티션 생성. 실제 생성한 설치 이미지 사이즈는 17.22GB 이므로 1.15GB 여유 있음.
Tahoe 설치 파일 용량이 17.1G 라서 21.5G 용량으로 파티션 생성. 실제 생성한 설치 이미지 사이즈는 18.44GB 이므로 2GB 여유 있음.
  디스크유틸리티에서 21G 파티션 나눈후 이미지 생성하면 225MB 가 부족하다고 나와서 안전하게 21.5GB 로 생성함.

JHFS+ Util R 는 Util 파티션에 남은 용량 전체를 할당한다.
```
~~Golden Gate 설치 파일 용량이 16.8G 라서 19.5G 용량으로 파티션 생성.~~

<br>

- arm 전용 MacOS 체크
  - Tahoe 까지는 x86_64, arm 까지 지원이었는데..
  - Goled Gate 부터는 arm 전용이라 인텔기반 맥에서는 설치 이미지를 만들수가 없음.
  - 확인 방법.
    ```sh
    lipo -archs "/Applications/Install macOS 27 Golden Gate.app/Contents/Resources/createinstallmedia"
    ```

- 파티션을 필요한 갯수만큼 추가해서 생성한다. Tahoe 까지 7개만 만들거라서 7개만 생성한다.
- Util 파티션은 남은 용량을 사용한다.
  - 차후에 새로운 OS 추가할 경우 Util 에서 파티션 분할해서 사용한다.
  - 디스크 유틸리티 앱에서 분할해도 되고
  - 터미널에서는 아래에서 확인
```sh
diskutil partitionDisk disk3 GPT \
 JHFS+ Catalina 9.5G \
 JHFS+ BigSur 14.5G \
 JHFS+ Monterey 15G \
 JHFS+ Ventura 15G \
 JHFS+ Sonoma 16.5G \
 JHFS+ Sequoia 18.5G \
 JHFS+ Tahoe 19.5G \
 JHFS+ Util R
```


### 파티션 분리할때 - 터미널에서 할 경우

파티션 분리 전에 가능한지 확인
```sh
diskutil verifyVolume /dev/disk3s8
```

오류가 없을때
```sh
sudo diskutil resizeVolume /dev/disk3s8 128g \
  JHFS+ NewPartition 25g
```

오류가 있을 경우에는 디스크 유틸리티 앱에서 해보고 안되면 Util 파티션을 포멧하고 분할을 하면 된다.
포멧하기 전에 백업 필수!!!!

---

<br><br>

## USB 드라이브의 파티션 별로 MacOS 설치 이미지 만들기

```sh
sudo /Applications/Install\ macOS\ Catalina.app/Contents/Resources/createinstallmedia --volume /Volumes/Catalina --nointeraction && \
sudo /Applications/Install\ macOS\ Big\ Sur.app/Contents/Resources/createinstallmedia --volume /Volumes/BigSur --nointeraction && \
sudo /Applications/Install\ macOS\ Monterey.app/Contents/Resources/createinstallmedia --volume /Volumes/Monterey --nointeraction && \
sudo /Applications/Install\ macOS\ Ventura.app/Contents/Resources/createinstallmedia --volume /Volumes/Ventura --nointeraction && \
sudo /Applications/Install\ macOS\ Sonoma.app/Contents/Resources/createinstallmedia --volume /Volumes/Sonoma --nointeraction && \
sudo /Applications/Install\ macOS\ Sequoia.app/Contents/Resources/createinstallmedia --volume /Volumes/Sequoia --nointeraction && \
sudo /Applications/Install\ macOS\ Tahoe.app/Contents/Resources/createinstallmedia --volume /Volumes/Tahoe --nointeraction && \
```

~~sudo /Applications/Install\ macOS\ 27\ Golden\ Gate.app/Contents/Resources/createinstallmedia --volume /Volumes/GoldenGate --nointeraction~~


---

## 맥 OS 설치하기 [OpenCore Lagacy Patcher 페이지 이동](https://github.com/dortania/OpenCore-Legacy-Patcher/releases)

### 설치할려고 하는 맥에서 OCLP latest 버전에서  pkg 파일 다운로드하기

#### 백업해야할 파일이 있다면 백업을 한다

- AutoPkg-Assets.pkg  는 받지 않는다.
- OpenCore-Patcher.pkg, OpenCore-Patcher-Uninstaller.pkg 두개의 파일을 다운로드한다.
- 기존에 OCLP 가 설치되어 있다면 uninstall 하기 위해서 OpenCore-Patcher-Uninstaller.pkg 다운로드한후 실행하면 삭제가 된다.
- OpenCore-Patcher.pkg 실행한후 설치를 한다.
- 대상 맥에 EFI 설치용 USB 드라이브를 꽂는다.
- OCLP 앱 실행한다
- Build and install OpenCore 클릭한후 EFI 설치용 USB 드라이브를 선택하여 설치를 한다.
  - OS 설치 USB 를 꽂았다면 : OS 설치 USB 드라이브를 선택하면 안된다.
- OS 설치 USB 를 꽂는다.
- 리부팅을 한다.
- 부팅후 여러 설치용 OS 와 EFI 가 리스트에 나오면 EFI 를 클릭해준다 (재부팅이 되는지 기억이....).
- 만약 재부팅이 되었다면 설치하고자 하는 OS 선택한다.
- 설치창에서 Disk Utility 창이 뜨면 메인 디스크선 선택후 파티션을 지운다.
- 파티션 지운후 Disk Utility 창에서 나온다.
- OS 설치한다.
- 재부팅 하기 전 또는 끝나면 OS 설치용 USB 드라이브는 제거한다.
- 설치가 끝난후 OCLP 앱이 실행이 안되어 있으면 실행을 한다.
- 메인 disk 에 EFI 설치를 위해 Build and install OpenCore 클릭해서 선택 드라이브는 반듯이 메인 disk 를 선택한다.
- 설치가 끝나면 재부팅 한다. 그때 EFI USB 드라이브를 제거한다.
- EFI USB 드라이브 없이 재부팅이 정상적으로 되는지 확인한다.

#### 정상적으로 부팅이 된후 디스플에이 해상도 변경이나 와이파이가 잡히지 않을때

- OCLP 앱을 실행한다.
- Pre-install ?? 버튼을 클릭해서 재설치를 한다.

