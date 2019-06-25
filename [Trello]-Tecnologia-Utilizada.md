#Camada Server
Para a camada de BD, uma opção seria a utilização de comunicação assíncrona do PosgreSQL via NOTIFY. Abaixo alguns links de material sobre a mesma :
https://www.postgresql.org/docs/9.3/static/libpq-notify.html
http://www.divillo.com/
http://bjorngylling.com/2011-04-13/postgres-listen-notify-with-node-js.html

#Camada Client
Para a camada client. utilizaríamos o Python como LP junto com a biblioteca psycopg (http://initd.org/psycopg/) para fazer a leitura das notificações e depois fazer o processamento necessário.
http://initd.org/psycopg/docs/advanced.html#async-notify