# 개요
코드 변경 시 Project에 적용한 code convention 설정을 기준으로 자동으로 fomatting 될 수 있도록, Intellij 설정을 추가 합니다.

## Intellij Code Convention 적용을 위한 설정 추가
![image](https://github.com/user-attachments/assets/04b2d74b-4db2-4ad9-bb85-ffe4ebe7320f)
- Settings -> Code Style -> Java 

![image](https://github.com/user-attachments/assets/6f285476-4792-44c9-909b-f2f3b23e5acd)
- foody project -> conventions -> `intellij-java-google-style.xml`

![image](https://github.com/user-attachments/assets/826822f7-bb2f-4ebb-99da-4eac1c679ccb)

![image](https://github.com/user-attachments/assets/a6c76f5c-e6b6-455d-aa3c-e961a53bb98a)
- Settings -> Code Style -> Blank Lines
  - After class header: 1
  - Before class end: 1

![image](https://github.com/user-attachments/assets/ec50b3a6-8c17-47eb-ad5d-3a4275e81f0e)
- Settings -> Actions on Save
  - [x] Reformat code
  - [x] Optimize imports

![image](https://github.com/user-attachments/assets/1aab4276-ceac-4a61-a805-097747f79aff)
- Settings -> general
  - [x] Remove trailing blank lines at the end of saved files
  - [x] Ensure evenry saved file ends with a line break