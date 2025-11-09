# 📊 Business Intelligence & Big Data Project  

---

## 🧠 Overview  

This project implements a **complete Business Intelligence pipeline**, from a transactional SQL database to analytical dashboards.  
It demonstrates how data can be transformed into strategic insights through **ETL processes** and **data visualization** tools.  

The project follows the full **decision-making workflow**:  
1. Building a transactional database (`comptoirDB`).  
2. Designing and implementing a **data warehouse** (R-OLAP star schema).  
3. Creating **ETL pipelines** with *Talend Open Studio*.  
4. Developing interactive **Power BI dashboards** for business analysis.  

---

## 🏗️ Architecture  

The architecture is divided into three main layers:  

### 1. Transactional Database – `comptoirDB`  
- Created in **Microsoft SQL Server**  
- Simulates a commercial system with:
  - Clients, Products, Categories, Orders, and Order Details  
- Data normalized in **3NF**  
- Scripts include keys, constraints, and sample data  

<img width="718" height="518" alt="image" src="https://github.com/user-attachments/assets/6e19c560-6567-4514-a28f-ec9268518e14" />


---

### 2. Data Warehouse (R-OLAP)  
- Star schema with:
  - **Dimension tables:** `Client_dim`, `Produit_dim`, `Temps_dim`  
  - **Fact table:** `Vente_fait`  
- Modeled for multi-dimensional analysis (by time, product, and client)  
- Implemented using **Talend ETL** for data extraction, transformation, and loading  

🧩 **Key mappings (source → target):**  
| Target Table | Target Attribute | Source Attribute | Type |
|---------------|------------------|------------------|------|
| Produit_dim | ref_produit | produits.ref_produit | Text |
| Produit_dim | nom_categorie | categories.nom_categorie | Text |
| Client_dim | code_client | clients.code_client | Text |
| Temps_dim | jour, mois, année | commandes.date_commande | Date |
| Vente_fait | clé, montant | joined sources | Numeric |



- Mapping in tMap (Produit_dim)
  
  <img width="751" height="320" alt="image" src="https://github.com/user-attachments/assets/47b95f33-db2e-4eb0-b23a-e052a3adf6a4" />
  

- Mapping (Client_dim)
  
  <img width="752" height="294" alt="image" src="https://github.com/user-attachments/assets/b0c0777b-41d1-4ddd-8b51-b5e81d8ddccc" />
  

- Date decomposition (Temps_dim)
  
  <img width="987" height="256" alt="image" src="https://github.com/user-attachments/assets/271173f9-67d4-4f9b-bb3f-662b4d9ac752" />
  

- Fact table mapping
  
  <img width="853" height="676" alt="image" src="https://github.com/user-attachments/assets/0a2c6020-6e2d-459a-a68d-207fd23dd244" />
  

  <img width="1016" height="407" alt="image" src="https://github.com/user-attachments/assets/df59fa22-f6fb-4d90-98e2-be5ca4acd274" />
  
  

- Validation of data consistency
  
  <img width="862" height="449" alt="image" src="https://github.com/user-attachments/assets/5762199a-9b38-4e4f-a0fa-720838ff084e" />


---

### 3. Data Visualization – Power BI  

Once the warehouse was built and populated, **Power BI** was used to visualize and analyze sales performance.  

🧠 **Main dashboards:**  
- 📈 Daily sales evolution (Area Chart)  
- 🧃 Sales by product category (Clustered Column Chart)  
- 🧍 Top customers by revenue (Bar Chart)  
- 🍰 Revenue by category & product (Pie Charts)  
- 🗺️ Geographic sales distribution (Map visualization)  

🖼️ **Screenshots to include:**  
- Star schema view in Power BI
  <img width="870" height="511" alt="image" src="https://github.com/user-attachments/assets/235daeae-6a2d-4c13-9690-d3bac4e4dc87" />

- Dashboards and insights
  
  Évolution des ventes journalières:
  <img width="861" height="493" alt="image" src="https://github.com/user-attachments/assets/be2b19e5-71fb-4aa9-b517-8cc7d403755a" />
  
  Répartition des ventes journalières par catégorie:
  <img width="861" height="491" alt="image" src="https://github.com/user-attachments/assets/e93da4c9-1f09-42d5-b5e9-fa8302e9be55" />
  
  Classement des clients par chiffre d'affaires:
  <img width="869" height="491" alt="image" src="https://github.com/user-attachments/assets/fdc41393-c436-40e2-80ed-0d566963f3f6" />
  
  Répartition du chiffre d'affaires par catégorie:
  <img width="860" height="483" alt="image" src="https://github.com/user-attachments/assets/5c541a53-bf6f-4bec-9138-3ab38875249a" />
  
  Répartition du chiffre d'affaires par produit:
  <img width="865" height="487" alt="image" src="https://github.com/user-attachments/assets/7ea8807a-3ad5-417d-8d6a-e961df83832c" />
  
  Répartition géographique des ventes:
  <img width="863" height="494" alt="image" src="https://github.com/user-attachments/assets/c8d5cf64-5d70-4c8e-bbf3-768b15f77486" />
  




---

## ⚙️ Technologies Used  

| Tool | Purpose |
|------|----------|
| **Microsoft SQL Server** | Transactional database (`comptoirDB`) |
| **Talend Open Studio** | ETL for data extraction, transformation, and loading |
| **Power BI Desktop** | Visualization and dashboards |
| **SQL** | Querying and schema creation |

---

## 🧩 ETL Workflow Summary  

1. **Extraction** – Retrieve data from `comptoirDB`  
2. **Transformation** – Apply joins, date parsing, and metric calculations in *Talend (tMap)*  
3. **Loading** – Populate dimension and fact tables in SQL Server  
4. **Visualization** – Import data into *Power BI* and build dashboards  



## 📈 Key Insights  

- Sales are **heavily concentrated** on a single client (`C001`, Paris).  
- The **"Boissons"** category generates more than **57%** of total revenue.  
- The top 3 products represent over **70%** of overall sales.  
- Strong potential risks due to dependency on limited clients/products.  

---

## 🎓 Conclusion  

This project covers the **entire BI lifecycle**, from database design to decision-making dashboards.  
It highlights the practical use of data engineering tools like **Talend** and **Power BI**, showing how raw data can evolve into strategic knowledge.  

> 💬 “Business Intelligence isn’t just about collecting data — it’s about transforming it into action.”

---

## 📚 Academic Context  
This project was completed as part of the *Informatique Décisionnelle et Big Data* module within the **Master of Excellence in Software Engineering** program at **Université Ibn Zohr**, under the supervision of **Prof. Y. AIT LAHCEN**.  

---

