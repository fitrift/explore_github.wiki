# Overview
Dokumen ini dijadikan sebagai blueprint untuk proses development

# Feature Summary
```mermaid
sequenceDiagram
    participant User
    participant View Page
    participant Bibit Core API
    User ->> View Page: click Ubah Email menu
    View Page ->> View Page: display PIN Challenge page
    User ->> View Page: input PIN
    View Page ->> Bibit Core API: POST https://api.bibit.id/auth/login/pin
    Bibit Core API ->> MySQL Database: check PIN on bb_user_pin
    MySQL Database -->> Bibit Core API: return:true
    alt incorrect PIN
        MySQL Database -->> Bibit Core API: return:false
        Bibit Core API ->> View Page: display alert "incorrect PIN"
    else incorrect PIN > limit
        MySQL Database -->> Bibit Core API: return:false
        Bibit Core API ->> View Page: display alert "PIN blocked"
    end
```
<details><summary> :cactus: Requirement </summary>
1. Data yang ditampilkan diurutkan berdasarkan nama <br>
2. Data akan disimpan di database MySQL Bibit
