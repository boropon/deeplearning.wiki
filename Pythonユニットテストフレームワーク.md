### １．概要  
　　Pythonには標準でunittestというユニットテスト用のモジュールがある。  
　　unittestは、JUnitの考え方をベースに開発されているので、  
　　xUnitを使用した経験があれば、抵抗なく使用できるはず。  
### ２．基本的な使い方  
**２－１．unittestをインポートする。**  
　　`> import unittest`  
**２－２．テスト対象のクラスをインポートする。**  
　　`> import xxxxx as target`  
**２－３．ターゲットの関数をコールして、アサート文で評価する。**  
　　tensorflowのconstant, add, Session.runメソッドをモックにして、  
　　関数がコールされたかどうかをチェックするサンプル。  
```
    def sample_add():
        node1 = tf.constant(3.0, tf.float32)
        node2 = tf.constant(4.0)
        node3 = tf.add(node1, node2)
        print("node3: ", node3)
        print("sess.run(node3): ", sess.run(node3))
```
```
    @mock.patch('tensorflow.Session.run')
    @mock.patch('tensorflow.add')
    @mock.patch('tensorflow.constant')
    def test_sample_add(self, constant, add, run):
        target.sample_add()
        calls = [mock.call(3.0, tf.float32), mock.call(4.0)]
        constant.asssert_has_calls(calls)
        add.assert_called()
        run.assert_called()
```
**２－４．テストを実行する。**  
　　`python -m unittest モジュール名`  
　　`python -m unittest モジュール名.クラス名`  
　　`python -m unittest モジュール名.クラス名.メソッド名`  
### ３．詳細  
　　[公式ドキュメント](https://docs.python.jp/3/library/unittest.html#assert-methods)  
