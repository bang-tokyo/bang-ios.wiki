1. mogeneratorのインストール
 ``` 
 brew install mogenerator
 ```

2. bang.xcdatamodeldを編集

 任意のエンティティを追加するなど編集をする
 この時、新しいエンティティを追加したら右ペインを出してClassを記載(ex: UserならUserDto)

3. モデルクラスを作成
 ```
 mogenerator -m bang/Scripts/Models/CoreData/bang.xcdatamodeld/bang.xcdatamodel --machine-dir   bang/Scripts/Models/CoreData/BaseClasses/ --human-dir bang/Scripts/Models/CoreData/ --template-var arc=true --swift
 ```