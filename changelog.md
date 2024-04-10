# [0.1.10](https://www.npmjs.com/package/near-payments/v/0.1.10)

### 이슈
- near payment import 후 vitest 실행시 import 관련 에러가 발생합니다.
- 카드번호 입력시 password 항목의 Input이 2개만 표기됩니다.

티켓: https://github.com/bytrustu/near-payments/issues/1

---

### vitest file import

> vite 빌드 옵션을 추가해 dist/index.js 파일 번들링하여 반영되도록 개선했습니다.

- 개선 전
![image](https://github.com/bytrustu/near-payments/assets/39726717/382579d4-f41a-4d9b-977b-758d5eeb7839)

- 개선 후
![image](https://github.com/bytrustu/near-payments/assets/39726717/867d1e71-e60e-4a5e-a8cb-337208ff1636)


### input type password

> TextField type이 password 인 경우, 동일한 UI를 반영하기 위해 Aria font로 일괄 적용했습니다.

![image](https://github.com/bytrustu/near-payments/assets/39726717/2b515085-40e4-4a81-b86d-ef226d02997f)

