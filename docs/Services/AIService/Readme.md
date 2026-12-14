# 🤖 AI Service

## 📋 Tổng quan

**Ngôn ngữ lập trình:** Python 3.11 + FastAPI  
**Port:** 8006  
**Database:** PostgreSQL (read-only)  
**Message Queue:** RabbitMQ  
**Trạng thái:** ✅ Hoạt động

AI Service là thành phần trí tuệ nhân tạo của hệ thống  **GreenEduMap**, cung cấp chatbot GreenBot hỗ trợ tra cứu thông tin môi trường và giáo dục, đồng thời thực hiện các tác vụ phân tích dữ liệu bằng Machine Learning, bao gồm phân vùng môi trường, dự báo chất lượng không khí và phân tích tương quan giữa môi trường với giáo dục.

---

## 🎯 Chức năng chính

### 💬 Chatbot GreenBot

**Trợ lý AI hỗ trợ tra cứu thông tin môi trường và giáo dục xanh.**

**Tiếp nhận câu hỏi qua API** - Xử lý yêu cầu người dùng thông qua API POST `/api/v1/ai/chat`.

**Nhận diện ý định (Intent Detection)** - Phân loại ý định người dùng bằng cơ chế Rule-based.

**Hỗ trợ truy vấn đa lĩnh vực** - Tra cứu thời tiết, dự báo thời tiết, AQI, nhiệt độ, giao thông, ngập lụt, trường học và phường/xã.

**Trích xuất thực thể (Entity Extraction)** - Nhận diện thành phố, phường/xã và tên trường từ nội dung câu hỏi.

**Tích hợp Environment Service** - Truy vấn dữ liệu thời tiết, chất lượng không khí và sự cố công khai.

**Khai thác dữ liệu không gian GeoJSON** - Đọc dữ liệu phường/xã từ Web App để hỗ trợ truy vấn theo khu vực.

**Tích hợp Google Gemini API** - Tạo câu trả lời bằng ngôn ngữ tự nhiên.

**Cơ chế dự phòng (Fallback)** - Sử dụng dữ liệu nội bộ khi Gemini không khả dụng hoặc chưa được cấu hình API key.

**So sánh thời tiết đa thành phố** - Hỗ trợ đối chiếu thông tin thời tiết giữa Hà Nội, Đà Nẵng và TP. Hồ Chí Minh.


### 🌳 Phân tích Dữ liệu Môi trường

**Phân tích chất lượng không khí**: Dự đoán chỉ số AQI từ dữ liệu cảm biến IoT bao gồm PM2.5, PM10, nhiệt độ và độ ẩm.

**Phát hiện bất thường**: Tự động detect các giá trị bất thường trong dữ liệu môi trường như đột biến nhiệt độ, độ ẩm hoặc nồng độ CO2.

**Dự báo xu hướng**: Predict biến đổi môi trường trong 7 ngày tới dựa trên dữ liệu lịch sử.

### 🎓 Xử lý Ngôn ngữ Tự nhiên (NLP)

**Phân tích văn bản giáo dục**: Trích xuất thông tin quan trọng từ tài liệu, bài viết về giáo dục môi trường.

**Phân loại nội dung**: Tự động gắn thẻ và phân loại nội dung giáo dục theo chủ đề.

**Sentiment Analysis**: Phân tích cảm xúc từ phản hồi người dùng để đánh giá chất lượng dịch vụ.

**Chatbot hỗ trợ**: Trả lời tự động các câu hỏi về môi trường và giáo dục xanh.

### 📊 Machine Learning Models

**Mô hình dự đoán**: Predict chất lượng môi trường tương lai và nhu cầu giáo dục theo khu vực.

**Mô hình phân cụm**: Cluster trường học và khu vực theo đặc điểm môi trường, tạo ra các vùng xanh/vàng/đỏ.

**Mô hình khuyến nghị**: Gợi ý trường học phù hợp và lộ trình di chuyển xanh cho người dùng.

---

## 🏗️ Kiến trúc Service

### Các thành phần chính:
- **NLP Engine** - Xử lý ngôn ngữ tự nhiên
- **Chat API (FastAPI)** - Tiếp nhận và xử lý yêu cầu chatbot GreenBot.
- **ML Models** - Machine learning predictions
- **Model Management** - Quản lý và load models
- **RabbitMQ Consumer** - Nhận message từ queue
- **PostgreSQL/PostGIS Integration** - Đọc dữ liệu lịch sử và dữ liệu không gian phục vụ phân tích.
- **Gemini Integration** - Sinh câu trả lời tự nhiên dựa trên dữ liệu truy vấn..

---

## 🔄 Luồng Xử lý Dữ liệu

### Xử lý theo Sự kiện
Dữ liệu từ IoT Sensor được gửi qua MQTT đến RabbitMQ. AI Service consume message, thực hiện phân tích và dự đoán, sau đó cập nhật kết quả vào database.
Client gửi câu hỏi qua API Gateway đến AI Service. GreenBot phân tích ý định, trích xuất thông tin, truy vấn dữ liệu liên quan và sử dụng Gemini để tạo câu trả lời. Nếu Gemini không khả dụng, hệ thống sử dụng dữ liệu nội bộ để phản hồi.

### Xử lý theo Yêu cầu
Client gửi request qua API Gateway, được route đến AI Service. Service xử lý bằng NLP hoặc ML models tùy theo yêu cầu, rồi trả về kết quả.
Client gửi request qua API Gateway đến AI Service. GreenBot phân tích ý định, truy vấn dữ liệu môi trường và giáo dục, sử dụng Gemini để tạo câu trả lời hoặc Fallback khi Gemini không khả dụng, sau đó trả kết quả về Client.

---

## 🔗 Tích hợp Services

- **Backend Core**: Nhận request phân tích, trả kết quả dự đoán, đồng bộ dữ liệu training
- **RabbitMQ**: Consumer nhận IoT data, Publisher gửi kết quả cho services khác
- **PostgreSQL + PostGIS**: Đọc dữ liệu lịch sử để train, lưu kết quả phân tích
- **Redis**: Cache kết quả dự đoán để tăng performance
- **Google Gemini API**: Hỗ trợ sinh câu trả lời tự nhiên cho chatbot.
- **OpenWeather và các nguồn dữ liệu công khai**: ổ sung thông tin thời tiết và môi trường thông qua các service tích hợp.
---

## 📊 Giám sát

- **Prometheus + Grafana** - Metrics monitoring
- **ELK Stack** - Logging với Elasticsearch, Logstash, Kibana
- **Jaeger** - Distributed tracing

---


## 🚀 Định hướng phát triển

- **Nâng cao độ chính xác dự báo** - Ứng dụng các mô hình AI/ML tiên tiến.
- **Học thích ứng (Adaptive Learning)** - Cập nhật và tối ưu mô hình theo dữ liệu mới.
- **Phát hiện sớm rủi ro môi trường** - Chủ động nhận diện và cảnh báo các nguy cơ tiềm ẩn.
- **Phân tích không gian đa lĩnh vực** - Kết nối dữ liệu môi trường, giáo dục và đô thị.
- **Hệ thống khuyến nghị thông minh** - Hỗ trợ ra quyết định dựa trên dữ liệu.
- **Nâng cấp GreenBot** - Tăng cường khả năng hiểu ngữ cảnh và khai thác tri thức chuyên sâu.
- **Hoàn thiện kiến trúc AI** - Hướng đến tự động hóa, liên thông và khả năng mở rộng.

---

## 📄 License

Dự án này được phân phối dưới [GNU General Public License v3.0](https://github.com/HoDuongQuocHuy278/GreenEduMap-DTUDZ/blob/main/LICENSE).
