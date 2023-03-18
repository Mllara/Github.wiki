**Quando cria uma branch no GitHub e quer "pegá-la" pelo terminal:**

-Para pegar a branch criada no GitHub: git pull origin + nome da branch

-Para "colocar" a branch no terminal vs code: git checkout + nome da branch

**Quando termina de modificar e precisa subir as alterações:**

-Adicione os arquivos de configuração para preparar o commit: git add .

******************
Não precisa :
-git init, pois já existe uma branch/pasta criada. o comando git init/b cria uma nova branch

-git remote add origin URL-GERADA-PELO-PASSO-2-AQUI porque já foi criada uma branch

*******************


-Crie um novo commit para os arquivos que irá subir para o repositório: git commit -m "first commit"

-Autorize o upload com seu login e senha: git push -u origin (na branch que vc criou)