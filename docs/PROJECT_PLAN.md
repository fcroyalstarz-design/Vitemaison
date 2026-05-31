# Plan du Projet Vitemaison

## Phase 1 : Configuration de Base (Semaine 1)
- [ ] Initialiser le backend Express
- [ ] Configurer la base de données MongoDB
- [ ] Mettre en place l'authentification JWT
- [ ] Créer la structure des modèles de données

## Phase 2 : Backend API (Semaine 2-3)

### Models
- [ ] User (Propriétaire)
- [ ] Property (Bien immobilier)
- [ ] Photo (Images du bien)
- [ ] TimeSlot (Créneaux horaires)
- [ ] Reservation (Réservation)

### Endpoints
- [ ] POST /api/auth/register - Créer un compte propriétaire
- [ ] POST /api/auth/login - Connexion
- [ ] POST /api/properties - Ajouter un bien
- [ ] GET /api/properties/:id - Voir détails du bien
- [ ] POST /api/properties/:id/photos - Ajouter des photos
- [ ] POST /api/timeslots - Créer des créneaux horaires
- [ ] GET /api/timeslots/:propertyId - Lister les créneaux disponibles
- [ ] POST /api/reservations - Créer une réservation
- [ ] GET /api/reservations/:propertyId - Voir les réservations

## Phase 3 : Frontend (Semaine 3-4)

### Pages
- [ ] Page d'accueil
- [ ] Page de connexion/inscription (propriétaires)
- [ ] Tableau de bord propriétaire
- [ ] Page de gestion des photos
- [ ] Page de gestion des créneaux horaires
- [ ] Page publique du bien avec galerie et calendrier
- [ ] Formulaire de réservation

## Phase 4 : Testing et Déploiement (Semaine 5)
- [ ] Tests unitaires
- [ ] Tests d'intégration
- [ ] Déploiement en production

## Structure des Données

### User
```
{
  _id: ObjectId,
  email: String (unique),
  password: String (hashé),
  name: String,
  phone: String,
  createdAt: Date
}
```

### Property
```
{
  _id: ObjectId,
  ownerId: ObjectId (ref User),
  title: String,
  description: String,
  address: String,
  photos: [ObjectId] (ref Photo),
  timeSlots: [ObjectId] (ref TimeSlot),
  createdAt: Date
}
```

### Photo
```
{
  _id: ObjectId,
  propertyId: ObjectId (ref Property),
  url: String,
  createdAt: Date
}
```

### TimeSlot
```
{
  _id: ObjectId,
  propertyId: ObjectId (ref Property),
  date: Date,
  startTime: String,
  endTime: String,
  isAvailable: Boolean,
  createdAt: Date
}
```

### Reservation
```
{
  _id: ObjectId,
  timeSlotId: ObjectId (ref TimeSlot),
  propertyId: ObjectId (ref Property),
  firstName: String,
  age: Number,
  householdSize: Number,
  phone: String,
  email: String,
  status: Enum (pending, confirmed, cancelled),
  createdAt: Date
}
```
