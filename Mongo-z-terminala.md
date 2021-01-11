`sudo systemctl restart mongod`

`sudo systemctl status mongod`

`mongo --port 28015`

`use alioko_db`

`db.alioko_db.insert(<here iban_insert>)` 
https://github.com/AliOko/alioko.github.io/blob/master/testedbyalioko/mongodb/iban_insert.json

`mongoimport --port 28015 --type csv -d alioko_db -c iban_csv --headerline csv-file.csv`