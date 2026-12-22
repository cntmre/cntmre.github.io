---
title: "이 블로그에 글 쓰는 방법"
description: "새 글 만들기, 수식과 코드 넣기"
slug: how-to-write
date: 2026-12-23T04:00:00+09:00
math: true
categories:
    - 안내
tags:
    - 블로그
---

## 새 글 만들기

1. 깃허브 저장소의 `content/post` 폴더에서 **Add file → Create new file**을 누릅니다.
2. 파일 이름 칸에 `글이름/index.md`를 적습니다. 글이름은 `duration-basics`처럼 영어로 적으면 주소가 깔끔합니다.
3. 아래 내용을 붙여 넣고 제목, 날짜, 카테고리를 바꿉니다.
4. **Commit changes**를 누르면 몇 분 안에 블로그에 올라갑니다.

```yaml
---
title: "글 제목"
description: "한 줄 요약"
date: 2026-12-23
math: true
categories:
    - 통계
tags:
    - 회귀분석
---

여기부터 본문을 씁니다.
```

카테고리는 `통계`, `금융`, `코딩`을 만들어 두었습니다. 날짜를 미래로 적으면 그날이 지나고 다시 배포될 때까지 글이 보이지 않습니다.

## 수식 넣기

맨 위에 `math: true`가 있으면 수식을 쓸 수 있습니다. 문장 안에서는 `$\bar{x}$`처럼 적으면 $\bar{x}$로 보입니다. 따로 한 줄을 차지하게 하려면 `$$`로 감쌉니다.

```markdown
$$
\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i
$$
```

$$
\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i
$$

## 코드 넣기

백틱 세 개 뒤에 언어 이름을 적으면 색이 입혀집니다.

```python
import statistics

returns = [0.01, -0.02, 0.03]
print(statistics.mean(returns))
```

## 이미지 넣기

글 폴더에 이미지를 함께 올리고 `![설명](파일이름.png)`이라고 적습니다. 맨 위에 `image: 파일이름.png`를 추가하면 목록에서 대표 이미지로 보입니다.
