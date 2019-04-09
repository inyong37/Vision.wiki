## IV. Optical Character Recognition to Path Planning (TODO)

### i. Tesseract [Github](https://github.com/tesseract-ocr/tesseract), [Demo](http://tesseract.projectnaptha.com/)

#### A. pytesseract [Github](https://github.com/madmaze/pytesseract), [pip](https://pypi.org/project/pytesseract/)
```
> pip install pytesseract
```

#### B. Install Windows Version [Github](https://github.com/tesseract-ocr/tesseract/wiki#windows), [Download](https://github.com/UB-Mannheim/tesseract/wiki) 
#### Tesseract training [Github](https://github.com/tesseract-ocr/tesseract/wiki/TrainingTesseract-4.00)
##### Variable-size Graph Specification Language (VGSL) [Github](https://github.com/tesseract-ocr/tesseract/wiki/VGSLSpecs)
##### StreetView Tensorflow Recurrent End-to-End Transcription (STREET) [Github](https://github.com/tensorflow/models/tree/master/research/street)
#### OCR Korean [Korean Blog](https://m.blog.naver.com/samsjang/220694855018)
#### Remove spaces [Korean Blog](https://hashcode.co.kr/questions/692/%EC%8A%A4%ED%8A%B8%EB%A7%81%EC%97%90-%EB%AA%A8%EB%93%A0-%EA%B3%B5%EB%B0%B1-%EB%AC%B8%EC%9E%90%EB%A5%BC-%EC%A0%9C%EA%B1%B0%ED%95%98%EA%B3%A0-%EC%8B%B6%EC%9D%80%EB%8D%B0-%EC%95%9E-%EB%92%A4-%EA%B3%B5%EB%B0%B1%EB%A7%8C-%EC%A0%9C%EA%B1%B0%EB%90%A9%EB%8B%88%EB%8B%A4)
#### Once you change the route, you need to turn off and restart Pycharm.
#### Remove special characters [Korean Blog](https://niceman.tistory.com/156)
#### Tesseract Optimal conditions [Korean Blog](https://creaby.tistory.com/17)
#### Color Reversal [Korean Blog](https://076923.github.io/posts/Python-opencv-11/)
```
image = cv2.bitwise_not(input_image)
```
#### Resize [Korean Blog](https://076923.github.io/posts/Python-opencv-8/)
```
image = cv2.resize(input_image, dsize=(0, 0), fx=0.3, fy=0.7, interpolation=cv2.INTER_LINEAR)
```