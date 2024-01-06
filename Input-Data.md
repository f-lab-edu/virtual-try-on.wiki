```
/kaggle/working/dataset/VITON-Clean/VITON_test
test_color  test_edge  test_img  test_pairs.txt
```
- test_img : 의류 착용할 사람 이미지

![image](https://github.com/f-lab-edu/virtual-try-on/assets/121914727/9882fb88-b324-4515-b2e2-c14d861c48a9)

- test_color : 착용할 의류 이미지

![image](https://github.com/f-lab-edu/virtual-try-on/assets/121914727/83e3bf45-9963-4985-bb80-1d137e63ed50)

- test_edge : 착용할 의류 이미지의 segmentation
> 제공된 code에서 input 이미지의 segmentation 지원하지 않음
> Hugging Face에서 의류 이미지 segmentation 출력결과 이용(https://huggingface.co/spaces/wildoctopus/cloth-segmentation)

![image](https://github.com/f-lab-edu/virtual-try-on/assets/121914727/19ac8d57-318f-4233-b036-572606eab9dc)


![image](https://github.com/f-lab-edu/virtual-try-on/assets/121914727/9b744b2a-ca44-46e4-89d8-e1b2ecae7b47)

Resizing 전처리(256*192)
```python
from PIL import Image
import glob

input_path = '/kaggle/input/custom-data1/color/*.jpg'
output_path = '/kaggle/working/dataset/VITON-Clean/VITON_test/test_color/'
file_list = [file for file in glob.glob(input_path)]

for f in file_list:
    img = Image.open(f)
    img_resize = img.resize((192, 256))
    path = output_path + f.split("/")[-1]
    img_resize.save(path)
```

