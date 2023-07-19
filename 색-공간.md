### 먼셀의 색체계(Munsell color theory)
- 앨버트 헨리 먼셀(Albert Henry Munsell) : 1858.01.06~1918.06.28
  - 미국의 화가, 색채 교육자
- 색의 세가지 속성인 색상(Hue), 명도(Value), 채도(Chroma)에 따라서 색상을 배치
- 1927년 'The Munsell Book of color'을 발간하여 색체계를 확립 
- 1940년 먼셀의 색체계는 감각적인 척도의 불규칙성으로 인해 미국 광학회(OAS)에 의해 수정됨
  - 'Munsell renotation'으로 수정됨
- 먼셀의 색체계 특징
  - 지각적인 통보에 따른 감각적 색체계를 구성
  - 빨강, 노랑, 초록, 파랑, 보라로 각각 다른 명도를 부여하여 인간의 시감 밝기에 따라 가장 높은 채도의 색을 각각 다른 명도로 부여함
- 먼셀의 색체계 세가지 속성
  - 색상(Hue)
    - 색채의 종류
    - 스펙트럼의 장파장과 단파장이 끝나는 색상
    - 빨강, 노랑, 초록, 파랑, 보라의 다섯가지 색을 기준
    - 이들 사이에 청록, 청자, 자주 등을 삽입하여 10색을 만듬
    - 이를 다시 10등분하여 100색상으로 만듬
  - 명도(Value)
    - 색의 밝기
    - 0에서 10가지 11단계로 조정할 수 있으나 0과 10은 완전한 검은색과 흰색
    - 실직적으로 9단계로 조절
    - 명도축은 그레이 스케일이라고 부른다.
  - 채도(Chroma)
    - 맑고 탁한 정도로 순수한 색을 가진 정도를 의미
    - 16단계
- 먼셀의 색체계 단위
  - H: R,Y,G,B,P의 1~10
  - V: 1~10
  - C: 1~16
  - H V/C: 5R 10/16

### 색 공간
#### RGB의 색 공간
- 웹 색상 표현의 기본 원리
- 색을 혼합하면 명도가 올라가는 가산 혼합 방식으로 색 표현

#### CMYK 색 공간
- 인쇄과정에 쓰이는 감산 혼합 방식
- 흰 바탕에 네 가지 잉크의 조합으로 색을 나타냄
- 색은 혼합하면 명도가 낮아지기에 감산 혼합이라고 한다.
- 4가지 색상은 옥색(Cyan), 자홍색(Magenta), 노랑(Yellow), 검정(Black)을 뜻한다.

#### HSV 색 공간
- 색상(Hue), 채도(Saturation), 명도(Value)를 기준으로 색을 구성하는 방식
- 감산 혼합이나 가산 혼합보다 색상의 지정이 직관적이기 때문에 시각 예술에 자주 쓰임
  - HSV 색 공간의 색은 어둡고 흐린 파랑과 같이 언어로 표현하기 적합하다
- 색상은 사람의 눈에 보이는 전자기파의 영역인 가시광선을 기반으로 한다.


#### 참조문서
- [색 공간 - 위키백과](https://ko.m.wikipedia.org/wiki/%EC%83%89_%EA%B3%B5%EA%B0%84)
- [먼셀의 색체계](https://travel-blog.tistory.com/125)
- [HSV 색 공간](https://ko.m.wikipedia.org/wiki/HSV_%EC%83%89_%EA%B3%B5%EA%B0%84)

#### LCH 관련
- [LCH is the best color space! - ATMOS](https://atmos.style/blog/lch-color-space)
- [LCH colors in CSS: what, why, and how?](https://lea.verou.me/2020/04/lch-colors-in-css-what-why-and-how/)
- [Perceptually uniform color spaces](https://programmingdesignsystems.com/color/perceptually-uniform-color-spaces/)

#### MDN 참고자료
- [sRGB](https://developer.mozilla.org/en-US/docs/Glossary/RGB)
- [hsl()](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/hsl)
- [lch()](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/lch)