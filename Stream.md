# Stream生成
## generate
`generate(Supplier<T> supplier) `  
supplierが作成した値を要素として無限に持つStreamを生成

## iterate
`iterate(T seed, UnaryOperator<T> operator)`  
Tを初期値として受け取ったUnaryOperatorが返す値を生成する

## reduce
**処理結果から集約処理を行う**  
`Optional<T> reduce(BinaryOperator<T> accumulator)`  
`T reduce(T identity, BinaryOperator<T> accumulator)`  
`<U> U reduce(U identity, BiFunction<U, ? super T, U> accumulator, BinaryOperator <U> combiner)`  