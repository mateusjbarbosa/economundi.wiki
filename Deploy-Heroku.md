heroku addons:create heroku-postgresql:hobby-dev -a <nome-projeto>
heroku addons (deve aparecer o addon criado no comando anterior)
heroku pg:info -a <nome-projeto> (deve aparece as informações do plano)
heroku pg:psql -a <nome-projeto> (conecta no banco)
heroku pg:psql -a economundi < <ddl.sql> (envia comandos para o banco de dados. Atenção: não precisa ter o comando de conecção no arquivo)