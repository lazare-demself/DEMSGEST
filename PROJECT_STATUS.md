# DEMSGEST 1.2.0 — état

Le paquet local fourni dans la conversation contient les modules Flutter de gestion financière : comptes et catégories préremplis, opérations offline, budgets, objectifs d'épargne, prêts et remboursements, bilan hebdomadaire/mensuel/annuel, exports CSV/PDF, PIN, biométrie, SQLCipher, sauvegarde AES-GCM et synchronisation Supabase.

La base Supabase `gnxhfnheoeyjxrykbugq` a été étendue avec les types de transactions de prêts et le montant actuel des objectifs d'épargne. Les contrôles de sécurité Supabase ont été exécutés et n'ont signalé aucun problème de sécurité.

**Validation locale incomplète :** l'environnement de génération ne dispose pas de Flutter/Dart. `flutter pub get`, `flutter analyze`, `flutter test`, les builds APK/Windows et les tests sur appareil réel doivent encore être exécutés sur une machine configurée. Aucun binaire APK/EXE n'est inclus.

Le code complet est livré séparément dans l'archive `DEMSGEST_1.2.0_project.zip` de la conversation. Après extraction, copier le contenu du dossier `DEMSGEST` à la racine du dépôt et pousser la branche `implementation/1.2.0`.