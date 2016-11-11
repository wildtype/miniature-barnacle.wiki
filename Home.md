# misc quick notes

#### Curl dengan output hanya header saja tanpa response body
```
curl -s -I -X METHOD http://alamat
```


#### Menambahkan user ke grup tambahan
```
usermod -a -G namagrup namauser
```

### Perl's DBI
#### Connect to sqlite
```perl
my $dbh = DBI->connect("dbi:SQLite:dbname=$dbfile","","");
```