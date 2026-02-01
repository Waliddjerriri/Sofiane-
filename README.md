# 📋 SNTF-GT Asset Management System

Un système de gestion des actifs SNTF avec authentification multi-langues, scan QR et gestion complète des équipements.

## 🌟 Fonctionnalités principales

### 🔐 Authentification & Sécurité
- **Connexion sécurisée** avec noms d'utilisateur/mots de passe
- **Système d'inscription** avec questions de sécurité
- **Récupération de mot de passe** avec vérification d'identité
- **Rôles utilisateurs** (Admin, Standard, Protégé)
- **Multi-langues** (العربية, English, Français)

### 📱 Interface Utilisateur
- Design responsive adapté aux mobiles (375x812px)
- Navigation intuitive avec barre de menus fixe
- Interface moderne avec effets visuels
- Thème bleu SNTF officiel

### 🏢 Gestion des Actifs
- **Scan QR Code** via caméra ou image
- **Ajout manuel** d'actifs avec formulaires détaillés
- **Types d'actifs supportés** :
  - Ordinateurs personnels (PC)
  - Imprimantes
  - Onduleurs (UPS)
  - Autres équipements
- **Détails techniques** spécifiques par type d'actif

### 🔧 Fonctionnalités Techniques
- **Historique de maintenance** complet
- **Statuts d'actifs** (Opérationnel, Nécessite inspection, Défectueux)
- **Rapports de travail** avec signatures numériques
- **Recherche et filtrage** avancés
- **Export/Import** via QR codes

### 👥 Gestion des Utilisateurs
- **Tableau de bord administrateur**
- **Gestion des comptes** (création, modification, suppression)
- **Contrôle des permissions**
- **Protection des comptes systèmes**

## 🚀 Installation

### Prérequis
- Navigateur web moderne (Chrome, Firefox, Edge)
- Connexion internet (pour les CDN)
- Caméra pour le scan QR (optionnel)

### Installation simple
1. **Télécharger les fichiers** :
   ```
   index.html
   styles.css
   script.js
   ```

2. **Placer les fichiers** dans le même dossier

3. **Ouvrir** `index.html` dans un navigateur

### Accès initial
- **Comptes administrateur par défaut** :
  - Utilisateur : `makhlouf` / Mot de passe : `1234`
  - Utilisateur : `benaffen` / Mot de passe : `4567`
  - Utilisateur : `zafane` / Mot de passe : `7890`

## 📖 Guide d'utilisation

### 1. Connexion
1. Ouvrir l'application dans le navigateur
2. Sélectionner la langue préférée
3. Entrer les identifiants
4. Cliquer sur "دخول" / "Login" / "Connexion"

### 2. Ajout d'un actif
1. Cliquer sur **"إضافة" / "Add" / "Ajouter"**
2. Remplir les informations de base :
   - ID de l'actif
   - Type d'équipement
   - Marque et modèle
   - Localisation
   - Date d'achat
3. Remplir les détails spécifiques selon le type
4. Cliquer sur **"حفظ الأصل الجديد" / "Save New Asset" / "Enregistrer"**

### 3. Scan QR Code
1. Cliquer sur **"مسح" / "Scan" / "Scanner"**
2. Pointer la caméra vers le code QR
3. L'application détecte automatiquement l'actif

### 4. Gestion de maintenance
1. Sélectionner un actif
2. **Modifier le statut** si nécessaire
3. **Démarrer une maintenance** :
   - Décrire les travaux effectués
   - Indiquer le temps passé
   - Lister les pièces utilisées
   - Signer le rapport
4. **Historique** : consulter toutes les interventions passées

### 5. Administration
1. Accéder au **"الملف" / "Profile" / "Profil"**
2. Section **"حسابي" / "My Account" / "Mon compte"** : informations personnelles
3. Section **"الحسابات المسجلة" / "Registered Accounts"** : gestion des utilisateurs
4. Section **"الأصول المسجلة" / "Registered Assets"** : vue d'ensemble des actifs
5. Section **"سجل الصيانة" / "Maintenance History"** : historique complet

## 🔧 Configuration

### Données par défaut
L'application inclut une base de données d'exemple avec :
- **10 actifs** de différents types
- **3 comptes administrateur**
- **Structure de stockage** prête à l'emploi

### Personnalisation
- **Logo** : Modifier l'URL dans le HTML
- **Couleurs** : Modifier les variables CSS
- **Traductions** : Ajouter dans l'objet `translations`
- **Comptes par défaut** : Modifier `DEFAULT_CREDENTIALS`

## 💾 Stockage des données

### Local Storage
- **sntf_gt_credentials** : Comptes utilisateurs
- **sntf_gt_assets** : Base de données des actifs
- **sntf_gt_work_history** : Historique de maintenance

### Structure des données
```javascript
// Actif
{
  id: "280222020150",
  type: "Printer (Imprimant)",
  brand: "CANON",
  model: "MF3010",
  location: "CHEF CM",
  purchaseDate: "2020-11-09",
  lastMaintenance: "2024-01-15",
  status: "Operational",
  color: "Color",
  faultReason: null
}

// Historique
{
  id: "unique_id",
  assetId: "280222020150",
  date: "2024-01-15",
  technician: "Nom Technicien",
  hours: "2.5",
  summary: "Description des travaux",
  parts: "Pièces utilisées",
  submittedBy: "utilisateur"
}
```

## 🌐 Support multi-langues

### Langues disponibles
- **العربية** (Arabe) - Langue par défaut
- **English** (Anglais)
- **Français** (Français)

### Ajouter une langue
1. Ajouter une nouvelle clé dans l'objet `translations`
2. Copier toutes les chaînes de traduction
3. Ajouter l'option dans le sélecteur HTML

## 🛠️ Développement

### Structure du projet
```
SNTF-Asset-Management/
├── index.html          # Structure HTML
├── styles.css          # Styles CSS
├── script.js          # Logique JavaScript
└── README.md          # Documentation
```

### Dépendances externes
- **HTML5 QR Code Scanner** : Scan de codes QR
- **Font Awesome** : Icônes
- **Google Fonts** (optionnel) : Polices

### Bonnes pratiques implémentées
- ✅ Code modulaire et commenté
- ✅ Gestion d'erreurs
- ✅ Validation des formulaires
- ✅ Stockage local sécurisé
- ✅ Interface responsive
- ✅ Accessibilité

## ⚠️ Dépannage

### Problèmes courants

| Problème | Solution |
|----------|----------|
| Caméra non détectée | Autoriser l'accès à la caméra, utiliser upload d'image |
| Données perdues | Vérifier Local Storage, restaurer depuis backup |
| Scan QR lent | Réduire la qualité dans `config` |
| Interface en anglais | Sélectionner العربية dans le sélecteur |

### Console d'erreurs
- **Erreur de permission** : Vérifier les autorisations du navigateur
- **Erreur de stockage** : Effacer le cache, réessayer
- **Erreur de scan** : Vérifier la qualité de l'image QR

## 🔄 Mises à jour

### Version actuelle
- **v1.0** : Version initiale avec toutes les fonctionnalités de base

### Améliorations prévues
- [ ] Synchronisation cloud
- [ ] Rapports PDF
- [ ] Notifications
- [ ] API REST
- [ ] Applications mobiles natives

## 📞 Support

### Contact
- **Développeur** : Équipe SNTF-GT
- **Email** : support@sntf.dz
- **Site web** : www.sntf.dz

### Documentation additionnelle
- Guide d'administration détaillé
- Manuel utilisateur complet
- API documentation (future)

## 📄 Licence

### Informations
- **Propriété** : Société Nationale des Transports Ferroviaires (SNTF)
- **Usage** : Interne à la société
- **Distribution** : Restreinte

### Restrictions
- ⚠️ Ne pas distribuer publiquement
- ⚠️ Ne pas modifier sans autorisation
- ⚠️ Usage commercial interdit

---

*Dernière mise à jour : Mars 2024*  
*Version : 1.0*  
*Développé pour SNTF-GT Asset Management*
