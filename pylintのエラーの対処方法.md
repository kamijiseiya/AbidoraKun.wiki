## Missing module docstring (missing-docstring)  

---------------------------------------  
ソースコードの1行目に以下のコメントを書けばいいらしい
```
"""このプログラムの意味を書く."""
```  

## Unused matplotlib.pyplot imported as plt (unused-import)  
---------------------------------------  
これはmatplotlib.pyplotをimporte下が使ってないという意味。
```
"""matplotlib.pyplotのimporte文を削除する"""
```  

## Invalid constant name "model" (invalid-name)
---------------------------------------  
これはmodelの名称が悪いという意味です。
```
"""constant の場合、(([A-Z_][A-Z0-9_]*)|(__.*__))$
の規則に従って命名するので、MODEL という名称にした"""
``` 