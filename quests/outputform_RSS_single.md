## prompts

```
가져온 기사 내용을 간략 정리

-title 과 content 필요

-title 그대로 사용

-content 는 50 자로 정리

[output form]
### RSS 기사 요약

#### **1. 기사 제목*

#### **2. 발행일 및 기사 링크**
**발행일:** 
**기사 링크:** 
[]()

{{ $json.title }}
{{ $json.link }}
{{ $json.isoDate }}
```

## output
```

[
{
"content": 
{
"parts": 
[
{
"text": 
"### RSS 기사 요약\n\n#### **1. 기사 제목**\n'433년만의 화해' 임진란 왜장 후손들, 의승병 추모탑 앞 사죄\n\n#### **2. 발행일 및 기사 링크**\n**발행일:** 2025-10-10\n**기사 링크:** [https://www.yna.co.kr/view/AKR20251010056600064](https://www.yna.co.kr/view/AKR20251010056600064)"
}
],
"role": 
"model"
},
"finishReason": 
"STOP",
"index": 
0
}
]
```