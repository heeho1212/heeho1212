# 공학과 AI 프로젝트

인공지능을 공부하며 카메라와 센서에서 얻은 정보를 로봇팔, 핸들, 문손잡이의 움직임으로 연결하는 장치를 만듭니다. 각 프로젝트에 설계를 바꾼 이유와 시제품에서 확인한 결과를 기록했습니다.

## 주요 프로젝트

<table>
<tr>
<td width="32%" align="center"><a href="https://github.com/heeho1212/esp32-smart-door"><img src="https://raw.githubusercontent.com/heeho1212/esp32-smart-door/main/assets/prototype.png" width="230" alt="스마트폰 명령으로 구동 팔이 손잡이를 누르기 전과 후"></a></td>
<td><strong><a href="https://github.com/heeho1212/esp32-smart-door">ESP32 자동 문 개방 보조 모듈</a></strong><br>2026.09–12 · ESP32 · BLE · Kotlin<br><br>구동 팔을 20 cm에서 7 cm로 줄이고 전원을 분리해 실제 현관문에서 개방과 입실을 시연했습니다.<br><br><a href="https://github.com/heeho1212/esp32-smart-door/blob/main/docs/report.pdf">보고서 PDF · 12쪽</a></td>
</tr>
<tr>
<td width="32%" align="center"><a href="https://github.com/heeho1212/shadow-cancelling-light"><img src="https://raw.githubusercontent.com/heeho1212/shadow-cancelling-light/main/assets/prototype.jpg" width="230" alt="두 대의 로봇팔과 LED를 마주 배치한 작업대"></a></td>
<td><strong><a href="https://github.com/heeho1212/shadow-cancelling-light">그림자 상쇄 로봇팔 조명</a></strong><br>2025 여름 · MediaPipe · RealSense · DOFBOT<br><br>두 조명이 반대편 손목을 따라 움직이도록 설계해 작업 영역의 그림자를 평균 64.49% 줄였습니다.<br><br><a href="https://github.com/heeho1212/shadow-cancelling-light/blob/main/docs/report.pdf">보고서 PDF · 8쪽</a></td>
</tr>
<tr>
<td width="32%" align="center"><a href="https://github.com/heeho1212/jetson_bike_yolo_d435"><img src="https://raw.githubusercontent.com/heeho1212/jetson_bike_yolo_d435/main/assets/prototype.png" width="230" alt="조향부와 후방 제어 장치를 장착한 시험 자전거"></a></td>
<td><strong><a href="https://github.com/heeho1212/jetson_bike_yolo_d435">자전거 자동 조향 보조 모듈</a></strong><br>2024.03–2025 봄 · Jetson Nano · YOLOv4 · Arduino<br><br>전방 거리에 따라 사람을 탐지하고 서보 제어를 Arduino에 맡겨 자전거에서 조향 보조를 시험했습니다.<br><br><a href="https://github.com/heeho1212/jetson_bike_yolo_d435/blob/main/docs/report.pdf">보고서 PDF · 6쪽</a></td>
</tr>
</table>

## 연구 발표와 수상

- **2025** · 포스코DX AI Youth Challenge, 한국인공지능산업협회장상 — 정밀 작업을 위한 지능형 조명 로봇팔
- **2025 춘계 · 2024 추계** · 한국멀티미디어학회 학술발표대회 — 자전거 주행 보조 연구

<!-- 논문은 연도, 제목, 학술지와 DOI를 확인한 뒤 이 섹션에 최신순으로 추가한다. -->


## 🎮 JTA v0.21 · ROAD 패치노트

[▶ 브라우저에서 플레이](https://jta-jeju-test-auto.scalyyak4.chatgpt.site) · 아라캠퍼스를 무대로 한 3D 오픈월드 게임

> 장비를 확보했다고 끝이 아닙니다. 조직원을 태우고 아지트까지 무사히 돌아오세요.

- **작전 개편** — 칠판에서 브리핑을 듣고 출동을 결정하세요. 이제 직접 차를 몰고 외곽 시설에 다녀와야 합니다.
- **실내 탐색** — 계단과 승강기로 층을 오갈 수 있습니다. 실내 지도에 현재 목표는 금색 점으로, 이동 경로는 가는 선으로 표시됩니다.
- **이어하기** — 작전 중 저장하면 현재 층과 위치, 차량, 조직원, 전투 상태까지 복원됩니다.

**첫 작전 추천 · D1 POWER PLAY**  
랍스터를 만난 뒤 아지트 칠판 앞에서 `E`를 누르세요. 전력팀의 실험 장비를 작업대에 인계하면 다음 준비 단계가 열립니다.
