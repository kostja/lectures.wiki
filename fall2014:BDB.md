DB API:
```
/* check `man dbopen` */
typedef struct {
     void  *data;
     size_t size;
} DBT;

typedef struct {
    int (*close)(const DB *db);
    int (*del)(const DB *db, const DBT *key);
    int (*get)(const DB *db, DBT *key, DBT *data);
    int (*put)(const DB *db, DBT *key, const DBT *data);
    int (*sync)(const DB *db);
} DB;

DB *dbopen(const char *file);
```

Recommendations for BTree:
```
/* check `man btree` */
typedef struct {
    unsigned int psize;      /* Basically based on Filesystem's block size - 4096 bytes*/
    unsigned int cachesize;  /* Size of BTree Cache */
    int          maxkeypage; /* Maximum of keys on BTree */
    int          minkeypage; /* Based on definition of BTree and BTREEINFO.psize */
    int        (*compare)(const DBT* key1, const DBT *key2); /* Compare function */
} BTREEINFO;
```

Suggestion: Create base for key scanning/iteration.