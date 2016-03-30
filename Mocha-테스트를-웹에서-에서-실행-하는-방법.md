# Mocha 테스트를 웹에서 에서 실행 하는 방법

- Mocha용 HTML 을 생성 하면됨..(너무 허무한가.... ㅡㅡ;;)
- 참고로 UI 테스트를 짜기위해서는...Karma 사용시 HTML 마크업을 동적으로 주입해야 한다는 무서운(?) 진실을 깨달음..

```html
<html>
<head>
    <meta charset="utf-8">
    <title>Mocha Tests</title>

    <link href="https://cdn.rawgit.com/mochajs/mocha/2.2.5/mocha.css" rel="stylesheet" />
    <link href="../../../css/editor.css" rel="stylesheet" />
    <link href="../../../css/component.css" rel="stylesheet" />
    <link href="../../../css/component_mediaquery.css" rel="stylesheet" />
    <link href="../../../css/inputarea.css" rel="stylesheet" />
    <link href="../../../css/theme.css" rel="stylesheet" />
    <link href="../../../css/theme_mediaquery.css" rel="stylesheet" />
</head>
<body>
<div id="mocha"></div>

<!-- Mocha -->
<!-- 웹에서 필요한 Mocha는 CDN 에서 불러옴. -->
<script src="https://cdn.rawgit.com/Automattic/expect.js/0.3.1/index.js"></script>
<script src="https://cdn.rawgit.com/mochajs/mocha/2.2.5/mocha.js"></script>

<!-- load all resources 
   여기에 테스트에 필요한 리소스 JS 를 선언한다.
-->
<script src="../test-resources.js"></script>
<script src="../test-resources-loader.js"></script>

<!-- test target -->
<script>mocha.setup('bdd')</script>

<!-- load test suite 
작성한 테스트 코드 JS 를 삽입한다.-->

<script src="../../src/editor/control/side/__tests__/se.editor.control.side.CompPanel-test.js"></script>

<script>
    mocha.checkLeaks();
    mocha.run();
</script>
</body>
</html>
```

