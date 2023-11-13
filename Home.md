```dart
import 'package:flutter/material.dart';
import 'package:fl_chart/fl_chart.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: StandPage(),
    );
  }
}

class StandPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // スタンド「スタープラチナ」のステータスデータ
    List<double> standStats = [5, 5, 3, 5, 3];

    return Scaffold(
      appBar: AppBar(
        title: Text('スタンドデータ'),
      ),
      body: Center(
        child: Row(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[StandRadarChart(standStats: standStats)],
        ),
      ),
    );
  }
}

/// スタンドのパラメータをレーダーチャートで表示
class StandRadarChart extends StatelessWidget {
  StandRadarChart({
    super.key,
    required this.standStats,
  });

  // タイトル
  final titles = ['パワー', 'スピード', '射程', '持続力', '精密動作', '成長性'];
  final List<double> standStats;

  @override
  Widget build(BuildContext context) {
    return AspectRatio(
      aspectRatio: 1 / 1,
      child: RadarChart(
        RadarChartData(
          dataSets: [
            RadarDataSet(
                dataEntries:
                    standStats.map((e) => RadarEntry(value: e)).toList(),
                borderColor: Colors.blue)
          ],
          getTitle: (index, angle) => RadarChartTitle(text: titles[index]),
          // チャートの目盛りのボーダー
          tickBorderData: const BorderSide(color: Colors.brown),
          //tickCount: 4,
          // タッチ動作と応答
          radarTouchData: RadarTouchData(
              // タッチ動作を有効にするか無効にするか
              enabled: true,
              // マウスカーソルの変更
              mouseCursorResolver: (event, touchResponse) => MouseCursor.defer,
              // タッチした時の処理
              touchCallback: (event, touchResponse) {},
              // ロングタップの継続時間
              longPressDuration: const Duration(milliseconds: 500),
              touchSpotThreshold: 10),
        ),
        swapAnimationDuration: Duration(milliseconds: 150), // Optional
        swapAnimationCurve: Curves.linear,
      ),
    );
  }
}

```