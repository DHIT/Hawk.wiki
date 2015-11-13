# DAO - Data Access Object

São classes destinadas a realizar operações de IO em algum tipo de repositório de dados. Geralmente possuem uma interface e pelo menos uma implementação. Ex.:


`    public interface IMyDAO {
        void insert(MyEntity myEntity);
    }`

`    public class MyDAO implements IMyDAO {
        public void insert(MyEntity myEntity) {
            // ... lógica para inserção
        }
    }`