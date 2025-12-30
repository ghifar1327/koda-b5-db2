```mermaid
erDiagram
user {
  int id pk
  string name
}

wallet {
  int no_rek pk
  int saldo
}

payment_non_user {
  int id pk
  string name
  int total
}

transfer_users {
  int id pk
  string name
  int nominal 
}

user ||--o{ wallet : has
user ||--o{ transfer_users : uses
payment_non_user ||--o{ user  : uses 
```
![alt](minitask2.png)
<!-- Ref: user.id < Penyimpanan_Dana.no_rek
Ref: user.name < Penyimpanan_Dana.saldo
Ref: user.name < transfer_users.nominal
Ref: user.name < transfer_users.name
Ref: user.name < transfer_users.id
Ref: payment_non_user.id < user.id -->
