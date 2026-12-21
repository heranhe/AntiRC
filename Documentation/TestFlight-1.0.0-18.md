# AntiRC 1.0.0 (18) TestFlight 发布记录

日期：2026-12-21（Asia/Shanghai）。基于 1.0.0 (17)。

## 改动

- **修复点击麦克风闪退**（TestFlight 反馈：1.0.0 (13)，iPhone 16 Pro Max，iOS 18.5）：网页在 WKWebView 中调用麦克风时，系统需读取 `NSMicrophoneUsageDescription`，缺失会直接终止进程。已在 Info.plist 补充：
  - `NSMicrophoneUsageDescription`
  - `NSSpeechRecognitionUsageDescription`（网页语音识别可能用到）
- **测试修复**：`FakeFrameInfo` 在新版 WebKit 中析构时 `CFRetain` 空对象导致测试进程 SIGTRAP（未修改的 17 上同样复现），改为测试期间常驻。

## 验证

- 原生测试：30 项全部通过（模拟器）。
- 归档产物 Info.plist 已确认包含麦克风权限说明，版本 1.0.0 (18)。
- 未完成：真机上点击麦克风、授权弹窗的实际验证。

## 上传

- Release 归档，自动签名（团队 `G6JJHZL29U`），`asc builds upload` 上传成功，处于 Apple 处理流程中。
