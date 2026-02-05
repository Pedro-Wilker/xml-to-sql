# 📄 Conversor XML para SQL - Sistema Contabilis

Sistema completo para converter arquivos XML do sistema Contabilis em comandos SQL INSERT.

## 🎯 Características

- ✅ **Duas versões**: Interface web e linha de comando Python
- ✅ **Flexível**: Funciona com qualquer estrutura de XML
- ✅ **Múltiplos arquivos**: Processa vários XMLs de uma vez
- ✅ **Personalização completa**: Schema, formatação de datas, campos NULL, etc.
- ✅ **Estatísticas detalhadas**: Veja quantos registros e tabelas foram processados
- ✅ **Fácil de usar**: Interface intuitiva com drag & drop

## 🌐 Versão Web (Recomendada)

### Como Usar

1. Abra o arquivo `xml_to_sql_converter.html` em qualquer navegador moderno
2. Arraste seus arquivos XML ou clique em "Selecionar Arquivo(s)"
3. Configure as opções conforme necessário
4. Clique em "Converter para SQL"
5. Baixe o arquivo SQL gerado

### Opções Disponíveis

- **Prefixo do Schema**: Adiciona prefixo nas tabelas (ex: `dbo.`, `public.`)
- **Incluir campos NULL**: Mantém ou remove campos com valor NULL
- **Formatar datas**: Converte datas de `dd/mm/yyyy` para `yyyy-mm-dd`
- **Adicionar comentários**: Inclui comentários explicativos no SQL

### Exemplo de Saída

```sql
-- Registro 1: ARRECADACAO
INSERT INTO ARRECADACAO (ds_memoriaCalculo, ds_observacao, dt_ano, dt_emissao, nu_cnpj, sq_arrecadacao, vl_total)
VALUES ('206999', 'TAXA DE LICENÇA...', 2013, '2013-09-02', '13810544000160', 376, 1500.0000);

-- Registro 2: AREA_UTILIZADA
INSERT INTO AREA_UTILIZADA (nm_areaUtilizada, nu_cnpj, sq_areaUtilizada, sq_economico, vl_frenteCoberta)
VALUES ('IMOVEL ALUGADO 1086', '13810544000160', 1, 566, 10.00);
```

## 🐍 Versão Python (Linha de Comando)

### Requisitos

- Python 3.6 ou superior
- Nenhuma biblioteca externa necessária (usa apenas bibliotecas padrão)

### Instalação

Não é necessário instalar nada, apenas tenha o Python instalado.

### Uso Básico

```bash
# Converter um arquivo
python xml_to_sql.py arquivo.xml

# Converter vários arquivos de uma pasta
python xml_to_sql.py pasta_com_xmls/

# Especificar arquivo de saída
python xml_to_sql.py arquivo.xml -o meu_sql.sql

# Com prefixo de schema
python xml_to_sql.py arquivo.xml --schema dbo.

# Sem campos NULL
python xml_to_sql.py arquivo.xml --no-null

# Sem formatar datas
python xml_to_sql.py arquivo.xml --no-format-dates

# Sem comentários
python xml_to_sql.py arquivo.xml --no-comments

# Modo verbose (mais informações)
python xml_to_sql.py arquivo.xml -v
```

### Exemplos Práticos

```bash
# Converter todos os XMLs de uma pasta para um único arquivo SQL
python xml_to_sql.py /caminho/para/xmls/ -o todos_registros.sql

# Converter com schema do SQL Server
python xml_to_sql.py arquivo.xml --schema dbo. -o sql_server.sql

# Converter apenas campos não-nulos, sem comentários
python xml_to_sql.py arquivo.xml --no-null --no-comments -o limpo.sql

# Processar múltiplos arquivos específicos
python xml_to_sql.py arrecadacao*.xml -o arrecadacoes.sql
```

## 📊 Formato XML Suportado

O sistema funciona com qualquer XML no formato Contabilis:

```xml
<?xml version="1.0" encoding="iso-8859-1" standalone="yes"?>
<Contabilis>
  <NOME_DA_TABELA>
    <campo1>valor1</campo1>
    <campo2>valor2</campo2>
    <campo3>valor3</campo3>
  </NOME_DA_TABELA>
</Contabilis>
```

### Tabelas Suportadas

O conversor funciona automaticamente com **QUALQUER** tabela, incluindo mas não limitado a:

- ARRECADACAO
- AREA_UTILIZADA
- AREA_IMOVEL
- CONTRIBUINTE
- TRIBUTO
- E qualquer outra tabela do sistema Contabilis

## 🔧 Tratamento de Dados

### Datas

Datas são automaticamente convertidas de:
- **Formato de entrada**: `02/09/2017 00:00:00`
- **Formato de saída**: `'2017-09-02 00:00:00'`

### Números

- Decimais mantêm o formato: `1500.0000` → `1500.0000`
- Inteiros sem aspas: `2013` → `2013`

### Strings

- Aspas simples são escapadas: `ABC'DEF` → `'ABC''DEF'`
- Caracteres especiais mantidos: `LICENÇA` → `'LICENÇA'`

### Valores NULL

- `null` (texto) → `NULL` (SQL)
- Campos vazios → `NULL`

## 📈 Estatísticas

Ambas as versões fornecem estatísticas detalhadas:

- Total de registros processados
- Total de campos
- Número de tabelas diferentes
- Quantidade de registros por tabela
- Tamanho do arquivo SQL gerado

## 🎨 Interface Web - Recursos

- **Drag & Drop**: Arraste arquivos diretamente
- **Múltiplos arquivos**: Processe vários XMLs de uma vez
- **Preview do SQL**: Veja o SQL gerado antes de baixar
- **Responsivo**: Funciona em desktop, tablet e celular
- **Visual moderno**: Interface limpa e profissional

## 🚀 Vantagens

### ✅ Você NÃO precisa:

- Criar um arquivo Python para cada XML
- Conhecer programação
- Instalar software adicional (versão web)
- Editar código para diferentes tabelas
- Configurar banco de dados

### ✅ O sistema automaticamente:

- Detecta o nome da tabela
- Identifica os campos
- Formata os valores corretamente
- Trata datas, números e strings
- Gera SQL válido e pronto para usar

## 💡 Casos de Uso

1. **Migração de dados**: Migre dados do Contabilis para outro sistema
2. **Backup**: Gere scripts SQL para backup
3. **Importação**: Importe dados em outro banco de dados
4. **Análise**: Processe XMLs para análise de dados
5. **Integração**: Integre com outros sistemas via SQL

## 🔒 Segurança e Privacidade

- **100% local**: A versão web processa tudo no navegador
- **Sem upload**: Seus dados nunca saem do seu computador
- **Código aberto**: Todo o código está disponível para auditoria

## 🐛 Solução de Problemas

### Erro: "Erro ao fazer parse do XML"

- Verifique se o arquivo XML está bem formatado
- Confira se tem a tag `<Contabilis>` no início
- Use um validador XML online

### Campos com caracteres estranhos

- Certifique-se que o XML está em encoding ISO-8859-1 ou UTF-8
- Use a versão Python com flag `-v` para ver detalhes

### SQL não funciona no banco

- Verifique se o nome da tabela está correto
- Confirme se os tipos de dados estão compatíveis
- Use a opção de schema correto (--schema)

## 📝 Licença

Código livre para uso pessoal e comercial.

## 🤝 Suporte

Para dúvidas ou problemas:
1. Verifique este README
2. Teste com um XML simples primeiro
3. Use o modo verbose (`-v`) na versão Python

## 🎯 Próximas Melhorias (Planejadas)

- [ ] Suporte para UPDATE e MERGE
- [ ] Validação de tipos de dados
- [ ] Geração de scripts CREATE TABLE
- [ ] Suporte para diferentes bancos (PostgreSQL, MySQL, etc)
- [ ] Compressão de saída
- [ ] Interface gráfica desktop

---

**Desenvolvido para facilitar a conversão de dados do sistema Contabilis** 🚀