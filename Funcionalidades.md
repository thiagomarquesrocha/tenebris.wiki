# Funcionalidades

1. Listar as obras de um determinado usuário


## 1. Listar as obras de um determinado usuário

Listar as obras que foram cadastradas por um determinado usuário

**URL**: /obra/listar

**Parâmetros**: ?id=XXX


***

**id** - Onde xxx é o id do usuário que deseja visualizar suas obras

## 2. Recomendar obras com a filtragem colaborativa

Listar as obras que foram recomendadas pelos usuários

**URL**: /obra/recomendacao/avaliacao

**Parâmetros**: ?userId=XXX&qtd=XX

* userId = Id do usuário que deseja visualizar as obras recomendas para ele
* qtd = Quantidade de obras que deseja receber como recomendação

**Retorno**:

``` Javascript

[
    {
        "id":33,
        "instituicao":"est",
        "area":"computação e informática",
        "autor":"thiago",
        "titulo":"teste",
        "resumo":"asdsadas",
        "data":"2016-07-03",
        "avaliacao":0,
        "file":"1467573438582.pdf",
        "media":0.0
    },
    ...
]
```

## 3. Recomendar obras com a filtragem baseada em conteúdo

Listar as obras compatíveis com o perfil do usuário

**URL**: /obra/recomendacao/perfil

**Parâmetros**: ?userId=XXX&qtd=XX

* userId = Id do usuário que deseja visualizar as obras recomendas para ele
* qtd = Quantidade de obras que deseja receber como recomendação

**Retorno**:

``` Javascript

[
    {
        "id":33,
        "instituicao":"est",
        "area":"computação e informática",
        "autor":"thiago",
        "titulo":"teste",
        "resumo":"asdsadas",
        "data":"2016-07-03",
        "avaliacao":0,
        "file":"1467573438582.pdf",
        "media":0.0
    },
    ...
]
```

## 4. Recomendar obras com técnica híbrida (colaborativa e baseada em conteúdo)

Listar as obras compatíveis com o perfil do usuário e avaliadas por outros usuários

**URL**: /obra/recomendacao

**Parâmetros**: ?userId=XXX&qtd=XX

* userId = Id do usuário que deseja visualizar as obras recomendas para ele
* qtd = Quantidade de obras que deseja receber como recomendação

**Retorno**:

``` Javascript

{
    "recommend": [
        {
            "id":33,
            "instituicao":"est",
            "area":"computação e informática",
            "autor":"thiago",
            "titulo":"teste",
            "resumo":"asdsadas",
            "data":"2016-07-03",
            "avaliacao":0,
            "file":"1467573438582.pdf",
            "media":0.0
        },
        ...
    ]
}

```

