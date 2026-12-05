♻️ Phân Loại Rác Thải Thông Minh (Garbage Classification with Deep Learning)

Dự án ứng dụng học sâu (Deep Learning) và thị giác máy tính (Computer Vision) để tự động nhận diện và phân loại hình ảnh rác thải vào các nhóm tương ứng, hỗ trợ quy trình tái chế và bảo vệ môi trường.

📋 Mục Lục

Giới thiệu

Tập dữ liệu (Dataset)

Kiến trúc mô hình

Cấu trúc thư mục

Cài đặt & Sử dụng

Kết quả huấn luyện

Hướng phát triển

📖 Giới thiệu

Việc phân loại rác tại nguồn đóng vai trò then chốt trong tái chế nhưng thường tốn nhiều nhân lực và dễ xảy ra sai sót. Dự án này xây dựng một mô hình mạng nơ-ron tích chập (CNN) sử dụng kỹ thuật Transfer Learning để phân loại nhanh chóng và chính xác các loại rác thải phổ biến thông qua hình ảnh.

🗂️ Tập dữ liệu (Dataset)

Dữ liệu huấn luyện bao gồm các hình ảnh rác thải được chia thành các danh mục chính (bạn có thể điều chỉnh lại danh sách này cho khớp với dataset thực tế của bạn):

Cardboard (Bìa carton)

Glass (Thủy tinh)

Metal (Kim loại)

Paper (Giấy)

Plastic (Nhựa)

Trash (Rác thải thông thường / Khác)

(Lưu ý: Dữ liệu ảnh gốc và các tệp trọng số mô hình đã được loại trừ khỏi Git thông qua .gitignore để tối ưu dung lượng).

🧠 Kiến trúc mô hình

Framework: TensorFlow / Keras

Kỹ thuật: Transfer Learning (sử dụng các mô hình tiền huấn luyện như MobileNetV2, ResNet50 hoặc EfficientNet) kết hợp với Data Augmentation (xoay, lật, thu phóng ảnh) để chống overfitting.

Hàm mất mát (Loss Function): Categorical Crossentropy

Bộ tối ưu hóa (Optimizer): Adam

📁 Cấu trúc thư mục

├── notebooks/
│   └── garbage-classification.ipynb   # Notebook huấn luyện và đánh giá mô hình
├── src/                             # Mã nguồn xử lý dữ liệu và dự đoán (nếu có)
├── .gitignore                       # Danh sách các tệp/thư mục bỏ qua khi đẩy lên Git
├── requirements.txt                 # Các thư viện cần thiết cho dự án
└── README.md                        # Tài liệu hướng dẫn dự án


⚙️ Cài đặt & Sử dụng

1. Cài đặt môi trường và thư viện

Khuyến khích sử dụng môi trường ảo (venv hoặc conda):

python -m venv venv
source venv/bin/activate  # Trên Linux/macOS
venv\Scripts\activate     # Trên Windows

pip install -r requirements.txt


(Các thư viện chính: tensorflow, numpy, pandas, matplotlib, scikit-learn, opencv-python, pillow)

2. Chạy huấn luyện / Dự đoán

Mở tệp Jupyter Notebook bằng VS Code, Jupyter Lab hoặc tải lên Kaggle/Google Colab để tiến hành huấn luyện và kiểm thử:

jupyter notebook notebooks/garbage-classification.ipynb


📊 Kết quả huấn luyện

(Bạn hãy cập nhật thông số thực tế sau khi chạy xong mô hình)

Độ chính xác trên tập huấn luyện (Train Accuracy): ~95.0%

Độ chính xác trên tập kiểm thử (Validation/Test Accuracy): ~90.5%

🚀 Hướng phát triển

[ ] Tối ưu hóa kích thước mô hình (chuyển sang TensorFlow Lite) để chạy trên thiết bị di động.

[ ] Xây dựng giao diện web (Streamlit / Gradio) cho phép người dùng tải ảnh lên để phân loại trực tiếp.

[ ] Tích hợp nhận diện thời gian thực qua camera (Real-time webcam detection).