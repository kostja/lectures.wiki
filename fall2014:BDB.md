```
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