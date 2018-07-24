# Papéis/Roles

* `admin`- Usuário administrador do sistema
* `blood_donator` - Usuário doador de sangue
* `blood_seeker` - Usuário que busca por sangue (cliente)  

# Usuários/Users

Propriedades comuns a todos os usuários

| *property name*      | *description*                            |
|----------------------|------------------------------------------|
| `name`               | Nome                                     |
| `email`              | Email                                    |
| `phone`              | Telefone                                 |
| `is_blood_donor`     | Usuário já é doador de sangue?           |
| `blood_type`         | Tipo sanguíneo                           |
| `state`              | Estado onde mora atualmente              |
| `city`               | Cidade onde mora                         |
| `cep`                | CEP da rua/bairro/município onde mora    |
| `address`            | Endereço                                 |
| `address_number`     | Número de residência                     |
| `address_district`   | Nome do bairro                           |
| `address_complement` | Complemento para localização do endereço |
| `token`              | Token de cadastro para o hemocentro      |

### `admin`

Propriedades visíveis apenas para o(s) administrador(es).

| *property name*         | *description*              |
|-------------------------|----------------------------|
| `user_id`               | ID de usuário              |
| `birthday`              | Data de nascimento         |
| `gender`                | Gênero                     |
| `weight`                | Peso                       |
| `last_donation`         | Data da última doação      |
| `next_donation`         | Data da próxima doação     |
| `registered_at`         | Data de cadastro/timestamp |
| `registration_location` | Localização de cadastro    |

### `blood_donator`

Propriedades visíveis apenas para doadores.

| *property name*      | *description*                                               |
|----------------------|-------------------------------------------------------------|
| `birthday`           | Data de nascimento                                          |
| `gender`             | Gênero                                                      |
| `weight`             | Peso                                                        |
| `last_donation`      | Data da última doação                                       |
| `next_donation`      | Data da próxima doação                                      |
| `blood_donations`    | Lista de datas de doações feitas                            |

### `blood_seeker`

Propriedades visíveis apenas para quem busca por sangue.

| *property name*         | *description*                                               |
|-------------------------|-------------------------------------------------------------|
| `birthday`              | Data de nascimento                                          |
| `gender`                | Gênero                                                      |
| `compatible_donors`     | Lista de doadores compatíveis (usando última pesquisa)      |
| `last_donation_request` | Data da última pesquisa por doadores                        |
| `successful_donations`  | Número de requisições de doação bem sucedidas               |

# Tipos de Sangue/BloodTypes

| *property name*      | *description*                                               |
|----------------------|-------------------------------------------------------------|
| `blood_type`         | Tipo sanguíneo                                              |
| `donate_blood_to`    | Lista de tipos sanguíneos aos quais pode doar               |
| `receive_blood_from` | Lista de tipos sanguíneos pelo os quais pode receber doação |
