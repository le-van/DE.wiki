### Định nghĩa Machine Learning

### Supervised Learning & Unsupervised Learning

|               | Supervised Learning   | Unsupervised Learning  |
| ------------- |:-------------:|:-----:|
| Input data    | (Feature, Label) | (Feature) |
| Output data   | f(x) -> y     |  Tuỳ thuộc vào bài toán |
| Cách đánh giá | Độ chính xác      | Tuỳ thuộc vào bài toán |
|               | Prediction (Regression)      | Clustering |
| Các loại      | Classification      | Topic Modeling |
|               |                     | Features Learning (PCA, SVD, NMF) |
| Discussion    | Cần dán nhãn cho dữ liệu -> tốn thời gian, công sức | Có triển vọng phát triển trong tương lai? |

### Linear Regression (hồi quy tuyến tính)
Với một tập dữ liệu đầu vào bao gồm (feature x, label y), cần học được 1 hàm y=h(x). Trong trường hợp linear regression, hàm h(x) là tuyến tính. ![](http://mathurl.com/hzs2x7v.png?raw=true).
Để đánh giá hàm h(x) là tốt hay không 