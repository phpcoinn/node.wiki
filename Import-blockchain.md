For faster syncing with network node admin can download blockchain snapshot and manualy import all blocks.

Blockchain snapshot is created daily on main node.


Download latest snapshot file from: https://phpcoin.net/download/blockchain.zip

```
cd /var/www/phpcoin/tmp
wget https://phpcoin.net/download/blockchain.zip
```

Extract zip archive:

```
unzip blockchain.zip
```

and import blockchain:

```
cd /var/www/phpcoin
php cli/util.php importchain tmp/blockchain.txt
```
Blockchain will be updated from current node block.

If want to import from start, node admin can before import clear all database with:

```
php cli/util.php clean
```

