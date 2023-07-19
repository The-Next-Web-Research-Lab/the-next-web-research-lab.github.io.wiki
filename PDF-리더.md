### PDF 리더
- https://github.com/mozilla/pdf.js 기반
- https://github.com/ChoDragon9/one-piece/tree/master/pdfjs-sample
- 최적화: 약 40KB 감소
```ts
// AS IS
import pdfjs, {
  PDFDocumentProxy,
  PDFPageProxy,
  PDFPromise,
  ViewportParameters
} from 'pdfjs-dist'

// TO BE
import { getDocument } from 'pdfjs-dist/lib/pdf'
import { PDFDocumentProxy, PDFPromise, PDFPageProxy } from 'pdfjs-dist'
```
- 폰트 미노출 현상
  - 경로 로그: `Warning: Error during font loading: The CMap "baseUrl" parameter must be specified, ensure that the "cMapUrl" and "cMapPacked" API parameters are provided.`
  - 해결 방법: getDocument 옵션에 `cMapUrl`, `cMapPacked` 추가
    - https://github.com/mozilla/pdf.js/blob/master/examples/components/simpleviewer.js
```ts
getDocument({
  url: path,
  cMapUrl: 'https://cdn.jsdelivr.net/npm/pdfjs-dist@2.2.228/cmaps/',
  cMapPacked: true
}).promise
```     