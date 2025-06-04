## Lista delle sezioni

Questo shortcode consente di generare la lista delle sezioni richieste dalla normativa sulla trasparenza, facilmente inseribile in qualsiasi pagina WordPress.

**Consigliato:**  
Crea una pagina dedicata chiamata "Amministrazione Trasparente" con slug `/amministrazione-trasparente` e inserisci lo shortcode.  
Per garantire la massima trasparenza e la conformità ai controlli automatici, aggiungi un link diretto a questa pagina dalla homepage del sito.

### Shortcode classico

```
[at-sezioni col="2" bar="2" con="1"]
```

| Parametro | Valori ammissibili | Default | Descrizione |
|-----------|--------------------|---------|-------------|
| col       | 1, 2, 3            | 1       | Numero di colonne della griglia |
| bar       | 0, 1, 2            | 0       | 0 = nessuna barra superiore<br>1 = barra con ricerca e link archivio<br>2 = barra con ricerca, link archivio e descrizione |
| con       | 0, 1               | 0       | 0 = non mostrare il contatore di voci per sezione<br>1 = mostra il contatore di voci per sezione |

---

## Nuovo shortcode Gutenberg

Per una maggiore flessibilità e compatibilità con il blocco Gutenberg, puoi utilizzare il nuovo shortcode:

```
[amministrazione-trasparente col="2" group_heading_level="h3" show_opacity="0" expandable_navigation="0" anchor=""]
```

| Parametro                | Valori ammissibili         | Default | Descrizione |
|--------------------------|---------------------------|---------|-------------|
| col                      | 1, 2, 3                   | 2       | Numero di colonne della griglia |
| group_heading_level      | h1, h2, h3, h4, h5, h6    | h3      | Livello del titolo dei gruppi/sezioni |
| show_opacity             | 0, 1                      | 0       | 1 = opacizza le voci senza contenuto |
| expandable_navigation    | 0, 1                      | 0       | 1 = abilita la navigazione espandibile |
| anchor                   | testo libero              |         | Anchor HTML personalizzato |
| class                    | testo libero              |         | Classe CSS aggiuntiva |
| style                    | es. "minimal"             |         | Stile CSS personalizzato |

**Esempio d’uso:**
```
[amministrazione-trasparente col="3" group_heading_level="h2" show_opacity="1" expandable_navigation="1"]
```

---

## Altri shortcode disponibili

| Shortcode         | Descrizione                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| `[at-desc]`       | Visualizza la descrizione generale di Amministrazione Trasparente.          |
| `[at-search]`     | Mostra una barra di ricerca orizzontale con filtro per tipologia.           |
| `[at-head]`       | Visualizza un sommario delle voci cliccabili (da usare con `[at-list]` o `[at-table]`). |
| `[at-list]`       | Elenca tutte le voci e sottovoci (obsoleto, usare solo se necessario).      |
| `[at-table]`      | Mostra la lista delle sezioni in due colonne (obsoleto).                    |

---

## Utilizzo negli sviluppi personalizzati

Tutti gli shortcode possono essere richiamati anche all’interno di template PHP o in integrazioni personalizzate tramite la funzione:

```php
<?php echo do_shortcode('[at-list]'); ?>
```

Sostituisci `[at-list]` con qualsiasi altro shortcode desiderato.