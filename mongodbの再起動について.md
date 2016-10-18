## 発生経路
* サーバメンテ後の再起動時に
 * `sudo service mongodb start` をしても `stop/waiting` ってなるやつ

## 対処法
* `/home/ait-admin/chatdb` 内の `mongod.lock` の所有者がait-adminになっていたため

## 解決法
* 所有者をmongodbに変更する． `chown mongod:mongod mongod.lock`
* ただ，この後にait-adminに戻しても動いたから正直謎．