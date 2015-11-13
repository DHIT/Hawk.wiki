# DAO - Data Access Object
São classes destinadas a realizar operações de IO em algum tipo de repositório de dados. Geralmente possuem uma interface e pelo menos uma implementação. Ex.:
`public interface IMyDAO {
\tvoid insert(MyEntity myEntity);
}`