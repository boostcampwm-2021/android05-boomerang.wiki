(작성중)
# 개요

## 요구사항

- 기존 동영상에 터치 등 추가적인 정보를 입력하면 그대로 그려지는 방식으로 반영되어, 다시 동영상으로 저장하는 기능을 구현하려고 함
- 화면 전체를 녹화하여 저장하는 것이 아닌, 동영상만 저장해야 함

## 사용기술 선택

### MediaProjection + VirtualDisplay

MediaProjection 클래스는 화면의 데이터를 가져올 수 있다. 이 데이터를 VirtualDisplay에서 읽어서 MediaCodec을 통해 인코딩하여 동영상으로 만들 수 있을 것이다.
하지만 이 방법은 화면 전체에 대한 영상이 만들어진다는 문제점이 존재한다. 따라서 이 방법은 제외하였다.

### SurfaceTexture

![Android graphics components](https://source.android.com/devices/graphics/images/ape-fwk-graphics.png)
(출처: [안드로이드 오픈 소스 프로젝트 문서](https://source.android.com/devices/graphics) CC BY 4.0)

안드로이드 오픈 소스 프로젝트(이하 AOSP) 문서에 따르면 MediaPlayer도 이미지 스트림 생성자가 될 수 있고, 이를 OpenGL ES 앱에서 소비할 수 있다.
이에 대한 대표적인 예시가 SurfaceTexture 클래스이다.

SurfaceTexture 클래스는 이름 그대로 Surface + Texture 이다. 이 텍스처는 SurfaceTexture로 전달되는 이미지 스트림에 해당되고, 우리 프로젝트에서는 동영상이 될 것이다. 위 예시에서 이미지 스트림 생성자는 MediaPlayer이고, 이미지 스트림 소비자는 SurfaceTexture가 되는 것이다.

OpenGL ES의 렌더링 과정 중에는 텍스처를 입히는 과정이 존재한다. 이 과정에서 이미지 스트림의 가장 최근 프레임을 텍스처로 삼아서 렌더링 과정에 포함시킨다. 이 과정에 더해 사용자 입력에 대응하는 추가적인 객체를 그릴 수 있을 것이라 예상하여 이 방법을 채택하게 되었다.

SurfaceTexture 레퍼런스 페이지에서 예시로 소개한 Apache License 2.0 으로 배포된 구글의 Grafika 앱의 구현 과정을 사용하고, 프로젝트의 요구사항에 맞게 수정과 개선 작업을 하는 방식으로 구현하기로 하였다(사용하고 수정한 소스 코드를 포함한 파일에 대한 명시 필요).

# 구현 과정

## 버전 설정
EGL은 안드로이드 10부터 1.5를 지원하기 때문에 그 이전의 안드로이드 버전을 지원하는 프로젝트에서 사용하기에는 부적절하다. 따라서 EGL 1.4를 사용하였다.

OpenGL ES는 약간 복잡한데, 모든 안드로이드 기기가 2.0을 지원하여야 하지만 3.0 버전부터는 제조사에 따라 선택적으로 지원하여도 된다. 그런데 프로젝트의 코드에서는 `glBlitFrameBuffer()`라는 3.0 버전부터 지원하는 함수를 사용하여 성능을 높일 것이기 때문에 3.0 버전을 지원하는 기기에서는 3.0을 사용하고 지원하지 않는 기기에서는 2.0을 사용하도록 구현하였다(이에 대한 내용은 아래 후술).

## EGL
OpenGL ES로 렌더링하기에 앞서, EGL을 생성, 초기화하여야 한다.

EGL은 OpenGL ES를 포함한 크로노스의 렌더링 API들과 OS의 윈도우 시스템(안드로이드에서는 WindowManager) 간의 인터페이스를 제공한다.
렌더링된 결과를 디스플레이에 표시해야 하는데 각 OS마다 표시하는 방법이 다르고, 이를 구현하는 인터페이스도 다르기 때문에 다양한 플랫폼에서 쓰이는 OpenGL ES에서는 이를 EGL을 통해 연결하는 것이다.

프로젝트에서 EGL을 설정한 과정은 아래 작성한 순서대로이다. 

### EGLDisplay

렌더링 할 수 있는 하드웨어 리소스를 얻어 EGL이 하드웨어의 API를 사용할 수 있도록 하는 과정

```kotlin
eglDisplay = EGL14.eglGetDisplay(EGL14.EGL_DEFAULT_DISPLAY)
if (eglDisplay === EGL14.EGL_NO_DISPLAY) throw Exception("EGLDisplay 가져오기 실패")
```

### EGL 초기화

위의 EGLDisplay를 필요로 함

```kotlin
if (!EGL14.eglInitialize(eglDisplay, version, 0, version, 0)) throw Exception("EGL 초기화 실패")
```

### EGL 렌더링 API 설정

OpenGL ES를 사용할 것을 지정

```kotlin
if (!EGL14.eglBindAPI(EGL14.EGL_OPENGL_ES_API)) throw Exception("EGL 렌더링 API 설정 실패")
```

### EGLConfig

OS의 WindowManager가 제공하는 기능들을 가지고 있음
EGLConfig를 통해 EGLContext와 EGLSurface를 생성할 수 있음

### EGLContext

`EGL14.eglBindAPI(EGL14.EGL_OPENGL_ES_API)`로 OpenGL ES를 선택하였으니 OpenGL ES의 Context를 생성함
생성할 OpenGL ES의 버전을 고를 수 있음. 3.0 버전으로 시도하고 실패시 2.0 버전을 다시 시도

### EGLSurface
생성자로 위의 EGLDisplay와 EGLConfig가 필요함

### EGL 설정 마무리

위의 코드들을 EGL에서 사용하도록 설정

```kotlin
if (!EGL14.eglMakeCurrent(eglDisplay, eglSurface, eglSurface, eglContext)) throw Exception("EGL Current 설정 실패")
```

## SurfaceTexture
동영상 이미지 스트림을 SurfaceTexture에서 받음
(여기서부터 작성해야 함. 이미지 스트림 소비자로서, 이미지 스트림 생성자인 MediaPlayer에 Surface를 제공함)


# 문제점 & 해결 과정

## 출력되는 동영상의 초당 프레임이 너무 낮음
`glBlitFrameBuffer()` 사용하여 두 번 그릴 것을 한 번만 그림

# 남은 과정들