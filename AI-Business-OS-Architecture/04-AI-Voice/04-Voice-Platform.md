# Voice Platform cho tiếng Việt

## Mục tiêu

Cho phép người dùng:
- Hỏi đáp.
- Tạo yêu cầu.
- Phê duyệt.
- Tra cứu ERP/CRM.
- Tìm kiếm tài liệu.
- Điều khiển workflow.
- Nhận thông báo bằng giọng nói.

## Kiến trúc

```mermaid
flowchart LR
  MIC[Microphone] --> VAD[VAD / Noise Suppression]
  VAD --> STREAM[Streaming Gateway]
  STREAM --> STT[STT Adapter]
  STT --> CM[Conversation Manager]
  CM --> AIGW[AI Gateway]
  AIGW --> TOOLS[Tool Gateway / Workflow]
  AIGW --> TTS[TTS Adapter]
  TTS --> STREAM
  STREAM --> SPK[Speaker]
```

## Interface pluggable

### STT Adapter

```text
transcribe(audio_stream, language, tenant_policy) -> partial/final transcript
```

### TTS Adapter

```text
synthesize(text, voice_profile, format) -> audio stream
```

## Các engine có thể tích hợp

- Whisper/faster-whisper.
- FunASR hoặc engine hỗ trợ streaming.
- Engine tiếng Việt triển khai nội bộ.
- Piper/Kokoro hoặc TTS tiếng Việt chuyên dụng.
- Cloud provider nếu tenant cho phép.

## Yêu cầu trải nghiệm

- Streaming partial transcript.
- Có nút sửa transcript.
- Xác nhận trước hành động ghi dữ liệu.
- Đọc lại số tiền, ngày tháng và tên người.
- Hỗ trợ barge-in.
- Timeout và fallback sang text.
- Chỉ giữ audio theo retention policy.

## Bảo mật

- Không dùng giọng nói làm yếu tố xác thực duy nhất cho giao dịch nhạy cảm.
- Sensitive action yêu cầu PIN, MFA hoặc click confirmation.
- Mã hóa audio.
- Có consent khi ghi âm.
