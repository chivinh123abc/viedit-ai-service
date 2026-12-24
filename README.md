# ViEdit AI · AI service

Gói Python `ai_service` xử lý các tác vụ ngôn ngữ và học máy. Backend gọi dịch vụ qua `ai_service/api/`. Kết quả trả về kèm mã đoạn, mã phương án và thông tin cần người biên tập kiểm tra.

- `translate/` và `context/` xử lý dịch nháp, hồ sơ nhân vật và dẫn chứng.
- `candidates/`, `features/` và `rank/` sinh phương án, trích đặc trưng và xếp hạng.
- `evaluation/` đo chất lượng ngoại tuyến trên nhãn đã khóa, tách khỏi dữ liệu suy luận.
- `prompts/` lưu chỉ dẫn sinh phương án có phiên bản.

Dùng Python 3.13 và `python -m pip install -r requirements.txt` trong kho này. Kiểm tra khung bằng `python -c "import ai_service.rank, ai_service.evaluation"`. Giữ trọng số và dữ liệu thật ngoài Git.
