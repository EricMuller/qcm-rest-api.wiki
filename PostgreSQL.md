1. Dupliquer une base de données sur le même moteur sous un nom différent
``` sql
select CURRENT_USER;
```

2. Dupliquer une base de données sur le même moteur sous un nom différent
 
Copie à l'identique, utilisez la commande sql :

``` sql
create database <nom_nouvelle_base> with template <base_convoitée> ;
```
Copie en changeant le tablespace et le propriétaire:
``` sql
create database <nom_nouvelle_base> with template <base_convoitée> tablespace <nouveau_tablespace> owner <nouveau_propriétaire>;
```

3. change owner

``` sql
ALTER DATABASE name OWNER TO new_owner;
```