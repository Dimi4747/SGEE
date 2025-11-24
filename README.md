1. Contexte et justification 
Les établissements d’enseignement supérieur font face à un afflux croissant d’étudiants, 
rendant les processus manuels d’enrôlement lents, coûteux et sujets aux erreurs. Le 
Système de Gestion d’Enrôlement des Étudiants (SGEE) vise à automatiser et sécuriser 
l’ensemble du processus d’inscription académique, de la collecte des informations à la 
production des documents officiels. 

Ce projet met en œuvre une architecture web moderne basée sur un backend en PHP 
(Laravel) et un frontend en React.js 

2. Objectifs du projet : 
- Digitaliser le processus d’enrôlement des étudiants.
- Automatiser la génération et l’envoi de documents (fiche d’enrôlement, quitus, reçus). 
- Sécuriser les échanges via des API protégées (JWT, middleware, validation).
- Permettre la gestion administrative (statistiques, listes, création de filières et 
départements). 
- Offrir un système de suivi et de mise à jour des paiements. 

3. Architecture technique 
Frontend : React.js 
 - Interface intuitive et réactive 
 - Gestion d’état (Redux / Pinia) 
 - Consommation sécurisée des API REST 
 
 
 
Filière/Classes :  
CDWFS Date :   
ProJet Fil Rouge 
 
Durée :  
40 
Enseignant : Dr NKONJOH NGOMADE Armel  & M. 
KEMKENG Aurélien Semestre 1 
 Année académique 
2025/2026 

- Génération et téléchargement de documents (PDF, QR Code) 
Backend : PHP (Laravel) 
- Création d’API REST sécurisées (JWT / Laravel Sanctum) 
- ORM Eloquent pour la base de données 
- Envoi d’e-mails (Mailables, Notifications) 
- Génération de PDF (Dompdf / Snappy) 
- Génération de QR Code (Simple QrCode) 
- Gestion des rôles et permissions (admin, étudiant) 
Base de données : MySQL / MariaDB 