# LocationViewWidget
현재 위치를 마커로 찍어주는 기능을 한다.

## 권한 추가

- AndroidManifest.xml
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- 위치 권한 추가 -->
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>

    <application
        android:label="indf_factory_sample_demo"
        android:name="${applicationName}"
        android:icon="@mipmap/ic_launcher">
        <meta-data
            android:name="com.google.android.geo.API_KEY"
            android:value="구글지도API키값"/>
        ...
```

## 샘플코드
```dart
final marker = Marker(
  markerId: MarkerId('shop'),
  position: LatLng(37.3595704, 127.105399),
  infoWindow: InfoWindow(
    title: "제목",
    snippet: "내용",
  ),
);
...
SizedBox(
    width: 300,
    height: 400,
    child: LocationViewWidget(marker: marker)
)
```

## 결과
<img width="407" alt="image" src="https://github.com/user-attachments/assets/ec526122-8286-4388-8178-3f0f90d36195" />
