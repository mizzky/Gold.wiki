# ネストクラス
## Outerクラスの中にあるメンバに[staticクラス]と[インナークラス]がある  
* staticクラス  
* 匿名クラス  
* ローカルクラス  

``` 
class Outer {
  class A { }
  static class B { }
}
```

### ネストクラスへのアクセス  
1.非staticクラスの場合  
`Outer.A a = new Outer().new A();`  
2.staticクラスの場合  
`Outer.B b = new Outer.B();`  

## ローカルクラス
* アクセス修飾子を使用できない
* static修飾子を使用できない
* abstract,final修飾子を使用できる
* 外側のクラスのメンバにアクセスできる
* ローカルクラスから外側のクラスのメソッドの引数およびローカル変数にアクセスするには各変数がfinalでなくてはいけないが、明示的な付与は不要

## 匿名クラス
* アクセス修飾子を使用できない
* static修飾子を使用できない
* abstract,final修飾子を使用できない
* 外側のクラスのメンバにアクセスできる

```
class Outer{
  void method(){
    new スーパークラス名またはインターフェース名(){
          //匿名クラス
    };
  }
}
```
匿名クラスの定義例  
```
void method(){
  MyInner obj = new MyInner(){
    public void methodA(){
      System.out.println("methodA");
    }
  };
  obj.methodA();//匿名クラスのメソッド呼び出し
}
```

