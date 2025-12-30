# Étude de Cas : Benchmark de Performances

Analyse comparative des performances de différentes variantes d'architecture de microservices avec tests de charge JMeter.

## Technologies

- **Spring Boot 3.x**
- **Java 17**
- **Apache JMeter**
- **MySQL/PostgreSQL**
- **Docker**

## Structure

Le projet contient plusieurs variantes d'architecture testées :

- **variant1** - Architecture de base
- **variant2** - Architecture optimisée
- **variant3** - Architecture haute performance

Chaque variante inclut ses résultats de benchmarks dans le dossier `jmeter-results/`.

## Types de Tests

Les tests de performance incluent :

- **read_heavy** - Charge importante en lecture
- **heavy_body** - Requêtes avec payloads volumineux
- **join_filter** - Opérations complexes (jointures/filtres)
- **mixed** - Charge mixte lecture/écriture

## Exécution des Benchmarks

### Lancer tous les benchmarks

```bash
./run_all_benchmarks.sh
```

### Lancer un benchmark spécifique

```bash
cd variant1
jmeter -n -t scenario_test.jmx -l results.jtl -e -o report/
```

## Visualisation des Résultats

Les résultats HTML sont générés dans `jmeter-results/` pour chaque scénario de test.

Ouvrez `index.html` dans un navigateur pour visualiser :
- Temps de réponse
- Throughput
- Taux d'erreur
- Statistiques personnalisées

## Analyse des Résultats

Chaque rapport JMeter inclut :

- **Dashboard** - Vue d'ensemble des performances
- **Response Times Over Time** - Évolution temporelle
- **Throughput** - Débit de transactions
- **Active Threads** - Utilisation des threads
- **Latencies** - Analyse de latence

## Auteur

**Karkachi Mohamed**
# Etude-de-Cas-Benchmark-de-performances-main
