# Configurando o composer para o gitlab

### Criando do access_token

Vá em https://gitlab.com/profile/personal_access_tokens

![personal-token](/uploads/f908a74f8db4ae1c331ff90cfdcfecf3/personal-token.png)

### Adicionando access_token no composer

Dentro do Homestead, edite o arquivo config.json

```
nano ~/.composer/config.json
```

Adicione o access_token e o repositorio, alterando o xxxxxxxxxxxxxxx

```json
{
    "config": {
        "gitlab-token": {
            "gitlab.com": "xxxxxxxxxxxxxxx"
        }
    },
    "repositories": [
        {
            "type": "git",
            "url": "git@gitlab.com:mixdinternet/starter.git"
        },
        {
            "type": "git",
            "url": "git@gitlab.com:mixdinternet/starter-lp.git"
        }
    ]
}
```

### Iniciando o projeto

```
composer create-project mixdinternet/starter:dev-master NomeDoProjeto
```

ou

```
composer create-project mixdinternet/starter-lp:dev-master NomeDoProjeto
```
