# Voice Sequence Flows

## Tạo yêu cầu bằng giọng nói

```mermaid
sequenceDiagram
  actor U as User
  participant V as Voice Client
  participant G as Voice Gateway
  participant S as STT
  participant C as Conversation Manager
  participant A as AI Gateway
  participant W as Workflow
  participant P as Policy

  U->>V: "Tạo yêu cầu tạm ứng 5 triệu..."
  V->>G: Audio stream
  G->>S: Streaming audio
  S-->>G: Transcript
  G->>C: Transcript + session
  C->>A: Intent extraction
  A-->>C: Structured request
  C->>P: Validate permission and fields
  P-->>C: Missing/confirmation required
  C-->>V: Đọc lại nội dung xác nhận
  U->>V: Xác nhận
  V->>G: Confirmation
  G->>C: Confirmed action
  C->>W: Start workflow
  W-->>C: Request ID
  C-->>V: TTS confirmation
```

## Phê duyệt bằng giọng nói

Không cho phép câu “đồng ý” đơn lẻ thực hiện phê duyệt nếu thiếu:
- Request ID.
- Nội dung tóm tắt.
- Số tiền.
- Người đề nghị.
- MFA hoặc xác nhận trên màn hình với giao dịch nhạy cảm.
