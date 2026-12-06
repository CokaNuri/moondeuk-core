# 문득 백엔드 — 핵심 코드 발췌

**문득**은 학습 자료(PDF·노션 등)를 올리면 AI가 퀴즈를 만들고, 잠금화면을 켤 때마다 한 문제씩 보여 줘 따로 시간을 내지 않아도 복습하게 해 주는 앱입니다.

- 서비스: https://moondeuk.kr
- App Store: https://apps.apple.com/kr/app/id6805761197
- Google Play: https://play.google.com/store/apps/details?id=kr.moondeuk.app

<p>
  <img src="docs/upload.png" width="200" alt="학습 자료 업로드">
  <img src="docs/lockscreen.png" width="200" alt="잠금화면 퀴즈">
  <img src="docs/home.png" width="200" alt="홈 화면">
  <img src="docs/report.png" width="200" alt="학습 리포트">
</p>

백엔드 저장소(Java · Spring Boot)는 3인 팀의 비공개 저장소라, 운영하면서 풀었던 문제와 직접 닿아 있는 코드만 골라 옮겼습니다. 팀이 함께 작성한 코드이며, 원래 패키지 경로를 그대로 두었습니다. 일부만 옮겼기 때문에 이 저장소만으로는 빌드되지 않습니다.

경로는 모두 `src/main/java/kr/moondeuk/api/` 아래입니다.

### 1. 큰 PDF를 쪽 단위로 잘라 병렬 처리

모델의 입력 용량 한도를 넘는 PDF는 퀴즈 생성 자체가 실패했습니다. 파일을 쪽 단위 조각으로 잘라 조각마다 따로 보내고 순서대로 다시 합칩니다.

- `review/generation/infrastructure/ai/splitter/pdf/PagePdfSlicer.java` — 쪽 단위로 자르기, 조각 크기 상한 처리
- `review/generation/application/PdfSlicingService.java` — 자르기 흐름 전체
- `review/generation/application/SlicedPdfQuizGenerator.java`

### 2. 단계별 큐 — 먼저 끝난 것부터 공개

자료 전체가 끝나야 퀴즈가 보이던 구조를 여섯 단계(파일 준비 → 전사 → 청킹 → 개념 추출 → 문항 생성 → 필터·공개)로 나누고, 단계 사이에 큐를 두었습니다. 검증을 통과한 문항은 전체 완료를 기다리지 않고 바로 공개됩니다.

- `review/generation/queue/application/GenerationQueues.java` — 단계 목록
- `review/generation/queue/application/*Worker.java` — 단계별 워커
- `review/generation/queue/application/QueueJobSweeper.java` — 멈춘 작업을 이어 주는 정체 감시
- `review/generation/queue/domain/`, `review/generation/queue/repository/` — 단계별 진행 상태 저장

### 3. 여러 작업을 번갈아 처리

큰 문서가 조각을 한꺼번에 큐에 세우면 뒤에 온 작은 문서가 그 뒤에서 기다렸습니다. 큐에는 작업마다 정해진 수만 세우고, 워커가 하나를 꺼낼 때 같은 작업의 다음 조각을 세우도록 바꿨습니다.

- `review/generation/queue/application/FairReleaser.java`
- `review/generation/queue/repository/FairReleaseRepository.java`

### 4. 채점 경로의 DB 커넥션 풀 교착

채점 트랜잭션이 커넥션을 쥔 채 알림 예약용 커넥션을 하나 더 요청해, 채점이 풀 크기만큼 겹치면 전부 멈췄습니다. 알림 예약을 채점 커밋 뒤로 옮겨 요청 하나가 커넥션을 1개만 쓰게 했습니다.

- `review/reviewcard/api/ReviewCardController.java` — 채점 커밋 뒤 알림 예약 호출
- `review/reviewcard/application/ReviewCompletionService.java`
- `push/repository/PushScheduleStoreImpl.java`, `push/application/PushRescheduler.java`

### 5. 회전된 PDF 자동 보정

90도·180도 돌아간 스캔본은 전사가 깨져 올린 자료와 다른 퀴즈가 만들어졌습니다. 쪽 방향을 판정해 바로 세운 뒤 처리합니다.

- `review/generation/application/rotation/PageRotationDetector.java` — 방향 판정
- `review/generation/application/rotation/RotationSamplePlan.java` — 전체 쪽 대신 표본만 판정
- `review/generation/infrastructure/ai/splitter/pdf/PdfPageRotator.java`, `TextLayerOrientation.java`

## 테스트

`src/test/java/kr/moondeuk/api/` 아래에 위 코드의 테스트를 함께 옮겼습니다.

- `review/ReviewCompletionPoolContentionTest.java` — 작은 풀에서 동시 채점해 교착이 재발하지 않는지 확인
- `review/ReviewCompletionConcurrencyTest.java` — 같은 카드 동시 채점
- `review/generation/queue/application/FairReleaserTest.java` — 큰 작업 뒤 작은 작업이 번갈아 처리되는지 확인
- `review/generation/infrastructure/ai/splitter/pdf/PagePdfSlicerTest.java`, `review/generation/application/rotation/*Test.java`
