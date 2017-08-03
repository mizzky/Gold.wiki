### 並行処理ユーティリティ(Concurrent Utilities)<br>
* カウンティングセマフォ


***
### CyclicBarrier<br>
並行処理を行っている各スレッドの足並みをそろえる
* トリップ（各スレッドの足並みが揃い、バリアを通過する）
CyclicBarrier

 - public int await() ::すべてのパーティーがawait()を呼び出すまで待機する。これによって足並みをそろえられる。 
***

### CopyOnWriteArrayList<br>
* リストの操作（addとか）の際にConcurrentModificationExceptionをスローしない<br>
* 変更操作が行われるときにリストのコピーに変更操作を行う->配列のサイズが大きいとオーバーヘッドが大きくなるため、<br>
CopyOnWriteArrayListは適さない

***

### Executorフレームワーク
 スレッドプールを利用した並列処理実行のためのフレームワーク。
「ExecutorService」インターフェースと「ScheduledExecutorService」の二つのインターフェース<br>
<br>
ExecutorService
<br>
* タスクの終了管理
* タスクの進行状況を管理する
<br>
ScheduledExecutorService
<br>
* タスクのスケジュール管理に関する機能

<hr>

### Fork/Join
* WorkStealingアルゴリズム<br>
ある程度の規模にならないと並列処理によるオーバーヘッドのほうが大きいかも。。。