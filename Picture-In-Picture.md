> https://www.getcontrast.io/learn/using-document-picture-in-picture-and-insertable-streams-apis-to-record-your-screen-and-camera

## Picture-in-Picture API
> https://developer.mozilla.org/en-US/docs/Web/API/Picture-in-Picture_API

Picture-in-Picture API를 사용하면 웹사이트는 항상 다른 창 위에 플로팅 비디오 창을 만들 수 있기 때문에 사용자는 다른 콘텐츠 사이트 및 디바이스 상의 애플리케이션과 상호 작용하면서 미디어를 계속 소비할 수 있습니다.

### Interfaces
[PictureInPictureWindow](https://developer.mozilla.org/en-US/docs/Web/API/PictureInPictureWindow)

플로팅 비디오 창을 나타냅니다. width  및 height 속성과 onresize  이벤트 핸들러 속성이 포함되어 있습니다.

### Instance methods
Picture-in-Picture API는 [HTMLVideoElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement) 및 [Document](https://developer.mozilla.org/en-US/docs/Web/API/Document) 인터페이스에 메서드를 추가하여 플로팅 비디오 창을 전환할 수 있도록 합니다.

#### Instance methods on the HTMLVideoElement interface
[HTMLVideoElement.requestPictureInPicture()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement/requestPictureInPicture)
사용자 에이전트가 비디오를  picture-in-picture 모드로 전환할 것을 요청합니다

#### Instance methods on the Document inteface
[Document.exitPictureInPicture()](https://developer.mozilla.org/en-US/docs/Web/API/Document/exitPictureInPicture)

사용자 에이전트가 picture-in-picture 모드의 요소를 원래 상자로 반환하도록 요청합니다.

## picture와 photo의 차이점은 무엇인가요?
"Picture"와 "photo"는 비슷한 의미를 가지고 있지만, 약간의 차이점이 있습니다. 다음은 그 차이점을 설명하는 몇 가지 사실입니다.

- "Picture"는 그림, 사진, 풍경 등을 의미하는 단어입니다. "Photo"는 사진을 의미하는 단어입니다. 즉, 모든 "photo"는 "picture"이지만, 모든 "picture"가 "photo"는 아닙니다. 
- "Picture"는 누군가가 그린 것이나 상상한 것을 나타낼 수 있습니다. 예를 들어, "I drew a picture of my dog." 또는 "I have a picture of him in my mind."과 같이 사용할 수 있습니다. "Photo"는 카메라로 찍은 것을 나타낼 수 있습니다. 예를 들어, "I took a photo of my dog." 또는 "I have a photo of him on my phone."과 같이 사용할 수 있습니다. 
- "Picture"는 영화나 텔레비전 프로그램을 나타낼 수 있습니다. 예를 들어, "I watched a good picture last night." 또는 "This is a picture-in-picture feature."과 같이 사용할 수 있습니다. "Photo"는 이러한 의미로 사용할 수 없습니다.  

#### 출처
- https://www.bing.com/search?q=picture+definition
- https://www.bing.com/search?q=picture+vs+photo
- https://www.bing.com/search?q=picture+movie
- https://ko.m.wikipedia.org/wiki/%ED%94%BD%EC%B2%98_%EC%9D%B8_%ED%94%BD%EC%B2%98

## Picture in picture 의 의미
["Picture-in-picture"는 텔레비전 수신기나 유사한 장치의 기능으로, 하나의 프로그램이 전체 TV 화면에 표시되는 동시에 하나 이상의 다른 프로그램이 내장된 창에 표시되는 기능입니다](https://www.collinsdictionary.com/dictionary/english/picture-in-picture)¹⁴. 이 기능은 일반적으로 뉴스 방송에서 사용되며, 주요 이벤트를 보고 있을 때 다른 채널에서 중요한 정보를 놓치지 않도록 도와줍니다¹.


(1) Picture-in-picture definition and meaning | Collins English Dictionary. https://www.collinsdictionary.com/dictionary/english/picture-in-picture.