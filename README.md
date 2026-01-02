# 📚 Projet Java Simple avec Maven

## 🚀 Description
Ce projet est une application Java simple construite avec Maven, conçue pour démontrer les bonnes pratiques de développement et d'intégration continue.

## 📂 Structure du Projet
```
lab28-main/
├── docs/                    # 📂 Documentation du projet
├── screen1.png             # 🖼️ Capture d'écran 1 de l'application
├── screen2.png             # 🖼️ Capture d'écran 2 de l'application
├── scripts/                # 📜 Scripts utilitaires
└── simple-java-project/    # 🏗️  Projet Java principal
    ├── pom.xml             # ⚙️ Fichier de configuration Maven
    ├── src/
    │   ├── main/
    │   │   └── java/com/example/
    │   │       └── App.java  # 🖥️ Classe principale de l'application
    │   └── test/
    │       └── java/com/example/
    │           └── AppTest.java  # 🧪 Tests unitaires
    └── target/             # 📦 Dossier de sortie de la compilation
```

## 🛠️ Prérequis
- Java 17 ou supérieur ☕
- Maven 3.6.0 ou supérieur 🏗️
- SonarQube (optionnel, pour l'analyse de code) 📊

## 🚀 Installation
1. Cloner le dépôt :
   ```bash
   git clone [URL_DU_DEPOT]
   cd lab28-main/simple-java-project
   ```

2. Compiler le projet :
   ```bash
   mvn clean install
   ```

## 🧪 Exécution des Tests
Pour exécuter les tests unitaires :
```bash
mvn test
```

## 🔍 Analyse du Code avec SonarQube
1. Démarrer le serveur SonarQube localement
2. Exécuter l'analyse :
   ```bash
   mvn sonar:sonar
   ```

## 📝 Fonctionnalités
- `add(int a, int b)` ➕ : Additionne deux nombres entiers
- `subtract(int a, int b)` ➖ : Soustrait deux nombres entiers

## 📊 Métriques du Projet
- Couverture de code : À définir après exécution des tests
- Nombre de lignes de code : ~30 lignes
- Dernière mise à jour : Janvier 2025

## 🤝 Contribution
1. Forkez le projet
2. Créez une branche pour votre fonctionnalité (`git checkout -b feature/ma-nouvelle-fonctionnalite`)
3. Committez vos changements (`git commit -m 'Ajout d\'une nouvelle fonctionnalité'`)
4. Poussez vers la branche (`git push origin feature/ma-nouvelle-fonctionnalite`)
5. Créez une Pull Request

## 📜 Licence
Ce projet est sous licence MIT - voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 📞 Contact
Pour toute question, veuillez ouvrir une issue sur le dépôt.

---
> Créé avec ❤️ par l'équipe de développement