# NGINX COM DOCKER SIMPLIFICADO PARA LINUX
### Seu NGIX estará em http://localhost:3030
### Digite os comandos na pasta raiz do projeto!
 Primeiro vamos criar um alias para facilitar.
> aqui nos criamos uma variável temporária em nosso sistema para facilitar a digitação
1.  `alias fmabh=$(pwd)"/fmabh.sh"`
> Aqui é criado uma imagem do docker baseada na ultima imagem Official do NGINX
2.  `fmabh build `
> Agora que temos a imagem podemos criar e iniciar o container
3.  `fmabh create`
> Use o ( stop ) e ( start ) quando ja temos o container criado!
4. `fmabh stop`
5. `fmabh start`
> Podemos acessar o terminal do container com ( bash )
6. `fmabh bash`
> Tambem temos a opção de remover tudo com ( remove )
7. `fmabh remove`

# Atenção!
### voce pode configurar os nomes e tag em conf/sh/configurar.conf
### Dentro de app/html/ ficara os arquivos staticos