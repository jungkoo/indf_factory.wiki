# SupabaseAutoScrollListWidget
supabase 의 결과값을 오토스크롤 처리 해주는 위젯이다.

### 의존성
의존성 참고 

```
dependencies:
  flutter:
    sdk: flutter
  supabase_flutter: ^2.8.2
  indf_factory:
    git:
      url: https://github.com/jungkoo/indf_factory.git
      ref: main
```

실제 구현한 indf_factory 에서는 아래 2개의 라이브러리를 써서 구현했다

-  supabase_flutter: ^2.8.2
-  infinite_scroll_pagination: ^5.0.0

### 샘플코드
```dart
import 'package:flutter/material.dart';
import 'package:indf_factory/board/list.dart';
import 'package:indf_factory/board/view.dart';
import 'package:indf_factory/supabase.dart';
import 'package:supabase_flutter/supabase_flutter.dart';

void main() {
  // Supabase url, key 세팅
  SupabaseInstance().initialize(
      '슈파베이스 유알엘',
      '슈파베이스 키'
  );
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
        useMaterial3: true,
      ),
      home: const MyHomePage(title: 'Flutter Demo Home Page'),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key, required this.title});
  final String title;

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
        title: Text(widget.title),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text(
              'Hello World',
            ),

            // Expanded(child: AutoScrollWidget(transformBuilder: myFetch()))
            Expanded(
              child: SupabaseAutoScrollListWidget(
                pageSize: 5,
                queryBuilder: (SupabaseClient client, int startRange, int endRange) async {
                  final response = await client.rpc('shop_service_distance', params: {
                    'p_name' : null,
                    'p_category' : null,
                    'p_limit' : 5,
                    'p_offset': startRange,
                    'p_x': null,
                    'p_y': null,
                    'p_distance': 1000,
                  });
                  return response.toList();
                },
                renderBuilder: (context, item, index) {
                  return MapDisplayWidget(title: "index: $index 결과", data: item); # <-- Map<String, dynamic> 값을 출력하기위한 위젯
                },
              ),
            )
          ],
        ),
      ),
    );
  }
}
```

### 결과 예시
![image](https://github.com/user-attachments/assets/a48a74ee-c33e-41b1-a862-dd766bf3e017)