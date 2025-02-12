# Trabalho Front End Gerenciador de Manutenção
**Objetivo:** Realizar o Front-End para a API do projeto .net de Gerenciador de Manutenção para a matéria de Projeto de Sistemas do curso Bacharelado em Sistemas de Informação.
### Integrantes do Grupo
Luiz Zottich,
Lucas Lopes,
Mafe Mattos,
Marlon Silva,
Wal Caldeira
### Tecnologias Utilizadas
Para a realização desse trabalho, foi utilizado o framework VUE e TypeScript
### Organização das Pastas
```
src/
├── assets/
├── components/
├── styles/
├── composables/
|   └── UseApi.ts
├── model/
│   ├── Equipamento.ts
|   ├── Item.ts
|   ├── Manutencao.ts
|   ├── Modelo.ts
│   ├── OrdemServico.ts
│   └── repositories/
|       ├── EquipamentoRepository.ts
|       ├── ItemRepository.ts
|       ├── ManutencaoRepository.ts
|       ├── ModeloRepository.ts
│       ├── OrdemServicoRepository.ts
│       └── apiRoutes/
|           ├── BaseConfig.ts
|           ├── EquipamentoRoutes.ts
|           ├── ItemRoutes.ts
|           ├── ManutencaoRoutes.ts
|           ├── ModeloRoutes.ts
|           └── OrdemServicoRoutes.ts
├── controller/
│    ├── EquipamentoController.ts
|    ├── ItemResponseController.ts
|    ├── ManutencaoController.ts
|    ├── ModeloResponseController.ts
|    └── OrdemServicoResponseController.ts
├── router/
│   └── index.ts
├── services/
│   ├── requires/
|   |   ├── factory.ts
│   │   └── requires.Resolucao.tss
|   ├── api.ts
│   └── axios.ts
├── view/
│   ├── generic/
|   ├── EquipamentoIndex.vue
|   ├── ItemIndex.vue
|   ├── ManutencaoIndex.vue
|   ├── ModeloIndex.vue
|   ├── Home.vue
│   └── OrdemServicoIndex.vue
├── main.ts
└── App.vue
```
## Instruções de Execução 
### Requerimentos
* .net 9.0
* node.js 23.0
### API
**Clone o repositorio e navegue até a pasta**
``` 
git clone https://github.com/commbeach/Trabalho1_PS
cd .\Gerenciador_Manutencao\
```
**Execute o projeto**
``` 
dotnet run
```
_Observação:_ utilize o swagger em http://localhost:5143/swagger para ver os endpoints
### Front-End
**Clone o repositorio**
``` 
git clone https://github.com/OnllyWal/VueFront_PS
```
**Instale as Dependências**
``` 
npm i
```
**Execute o Projeto**
``` 
npm run dev
```



