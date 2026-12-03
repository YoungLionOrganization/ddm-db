# Teknik dayanaklar

Aşağıdaki bölümler özgün taslaktan alınmıştır. Örnek ID ve byte düzenlerinin durumu merkezi karar kaydında izlenir.

# 18. RowPageDDM

RowPageDDM disk tabanlı kayıt yönetimi ve DDM DB'nin OLTP storage engine'i için optimize edilmelidir.

Slotted page mimarisi kullan.

```text
PAGE START
+---------------------------+
| Page Header               |
+---------------------------+
| Slot Directory            |
| Slot 0: Offset, Length    |
| Slot 1: Offset, Length    |
+---------------------------+
| Free Space                |
+---------------------------+
| Record Payloads           |
+---------------------------+
PAGE END
```

Page boyutu configurable olmalıdır.

Örnek page boyutları:

```text
4 KiB
8 KiB
16 KiB
32 KiB
64 KiB
```

Bu değerler zorunlu tek seçenekler olmamalıdır.

Page header aşağıdaki bilgileri içerebilir:

```text
PAGE_ID
PAGE_TYPE
PAGE_VERSION
PAGE_GENERATION
SLOT_COUNT
FREE_SPACE_START
FREE_SPACE_END
PAGE_LSN
CHECKSUM
FLAGS
```

Slot directory:

```text
RECORD_OFFSET
RECORD_LENGTH
SLOT_GENERATION
SLOT_FLAGS
```

Record:

```text
SCHEMA_REFERENCE
RECORD_METADATA
FIELD_PAYLOAD
```

32 byte'lık basitleştirilmiş page örneği:

```text
0000: 01 01 02 00 10 00 16 00
0008: 16 00 05 00 1B 00 05 00
0010: 00 00 00 00 00 00
0016: 01 00 01 00 14
001B: 01 01 01 00 19
```

Bu örnekte ilk 8 byte header, sonraki 8 byte slot directory'dir.

Record konumu değişse bile slot identity korunabilmelidir.

Bir STRING veya UINT genişlediğinde:

1. Mevcut slot kapasitesini kontrol et.
2. Page free space kontrolü yap.
3. Gerekirse record relocate et.
4. Slot offset'ini güncelle.
5. Gerekirse overflow page kullan.
6. Referans bütünlüğünü koru.
7. Transaction ve recovery metadata'sını güncelle.

Page compaction, fragmentation, free-space map ve vacuum mekanizmaları geliştir.

---


# 19. ColumnarDDM

ColumnarDDM satırları değil sütunları fiziksel olarak saklamalıdır.

Örnek veri:

```text
id       name      age
1        Ali       20
256      Ece       NULL
65536    Çağ       21
```

Mantıksal schema:

```text
id:   UINT
name: STRING
age:  UINT, nullable
```

Physical column descriptors:

```text
id:
    TYPE = UINT
    ENCODING = FIXED_WIDTH
    WIDTH = 3

name:
    TYPE = STRING
    ENCODING = OFFSET_TABLE

age:
    TYPE = UINT
    ENCODING = FIXED_WITH_VALIDITY
    WIDTH = 1
```

TYPE schema üzerinden biliniyorsa column directory içerisinde yeniden saklanması zorunlu değildir.

Self-describing column section'larında bağımsız TYPE tanımı bulunabilir. Bu durum gerekli context'e göre belirlenmelidir.

## 19.1. Columnar layout

```text
COLUMNAR HEADER

SCHEMA_REFERENCE
COLUMN_COUNT
ROW_COUNT

COLUMN_DIRECTORY
    FIELD_ID
    ENCODING
    WIDTH
    OFFSET
    LENGTH

COLUMN_BLOCKS
```

Gerekirse column descriptor TYPE veya TYPE_REFERENCE içerebilir.

## 19.2. UINT column

```text
TYPE = UINT
WIDTH = 3
COUNT = 3

01 00 00
00 01 00
00 00 01
```

Payload boyutu 9 byte.

TYPE ve WIDTH her VALUE için tekrarlanmaz.

## 19.3. STRING column

```text
VALUES:
    Ali
    Ece
    Çağ
```

Offset table:

```text
00 00 03 00 06 00 0B 00
```

Data:

```text
41 6C 69
45 63 65
C3 87 61 C4 9F
```

Offset table 8 byte, STRING data 11 byte.

Toplam 19 byte.

## 19.4. Nullable UINT column

```text
VALUES:
    20
    NULL
    21
```

Validity bitmap:

```text
00000101
```

Hexadecimal:

```text
05
```

Data:

```text
14 00 15
```

Tam payload:

```text
05 14 00 15
```

NULL slot içerisindeki `00` VALUE olarak yorumlanmamalıdır.

## 19.5. Tam ColumnarDDM binary örneği

Bu örnekte bağımsız okunabilen column descriptor'ları için TYPE alanı bulunmaktadır.

Yerel encoding kodları:

```text
01 = FIXED_WIDTH
02 = OFFSET_TABLE
03 = FIXED_WITH_VALIDITY
```

Column header:

```text
01
03 00
03 00
```

Column directory:

```text
01 03 01 03 00 20 00 09 00
02 05 02 00 00 29 00 13 00
03 03 03 01 00 3C 00 04 00
```

Directory'deki her entry:

```text
FIELD_ID | TYPE | ENCODING | WIDTH | OFFSET | LENGTH
```

Payload:

```text
0000: 01 03 00 03 00 01 03 01 03 00 20 00 09 00 02 05
0010: 02 00 00 29 00 13 00 03 03 03 01 00 3C 00 04 00
0020: 01 00 00 00 01 00 00 00 01 00 00 03 00 06 00 0B
0030: 00 41 6C 69 45 63 65 C3 87 61 C4 9F 05 14 00 15
```

Toplam 64 byte.

Global header ve registry'ler dahil değildir.

Bu örneğin optimize edilmiş, schema-dependent versiyonunda TYPE alanları column directory'den de kaldırılabilir.

## 19.6. Row groups

Bir milyon kaydı tek bir column block olarak saklama zorunluluğu olmamalıdır.

```text
ROW_GROUP 0
    id WIDTH = 1

ROW_GROUP 1
    id WIDTH = 2

ROW_GROUP 2
    id WIDTH = 3

ROW_GROUP 3
    id WIDTH = 4
```

Mantıksal column tipi bütün gruplarda UINT kalır.

Her row group kendi encoding ve compression metadata'sına sahip olabilir.

ColumnarDDM aşağıdaki özellikleri desteklemelidir:

- Column projection.
- Predicate pushdown.
- Zone maps.
- Block-level minimum ve maximum.
- Null counts.
- Dictionary statistics.
- Vectorized scanning.
- Late materialization.
- Column pruning.
- Adaptive integer width.
- Variable-width STRING.
- Nested columns.
- List columns.
- Optional field bitmap.
- Block compression.
- Immutable column blocks.
- Update delta blocks.
- Compaction.

Nested LIST ve RECORD column'ları için parent-child offset, presence ve validity ilişkileri tasarlanmalıdır.

Variable-width STRING güncellemeleri bütün dosyanın yeniden yazılmasına neden olmamalıdır. Block-level replacement veya delta storage değerlendir.

---


# 20. KeyValueDDM

KeyValueDDM doğrudan key üzerinden VALUE erişimini optimize etmelidir.

Key yalnızca STRING olmak zorunda değildir.

Geçerli key tipleri arasında:

```text
STRING
INT
UINT
BYTES
TUPLE
Supported custom canonical types
```

bulunabilir.

Heterogeneous key-value entry örneği:

```text
KEY_TYPE | KEY_LENGTH | KEY
VALUE_TYPE | VALUE_LENGTH | VALUE
```

Binary:

```text
05 01 00 61 | 03 01 00 FF
05 01 00 62 | 03 02 00 00 01
```

Key ve VALUE tipleri ortak descriptor üzerinden belirlenebiliyorsa TYPE kaldırılmalıdır.

KeyValueDDM aşağıdaki bileşenleri içerebilir:

```text
HASH_DIRECTORY
BUCKETS
KEY_VALUE_BLOCKS
OVERFLOW_STORAGE
FREE_SPACE_MANAGER
```

Hash çakışmaları yalnızca hash karşılaştırılarak çözülemez; mantıksal key equality de doğrulanmalıdır.

Value büyüdüğünde relocation veya append-only update kullanılabilir.

Persistent hash table, dynamic resizing, bucket splitting ve collision management geliştir.

---


# 21. IndexDDM

IndexDDM kalıcı indeks veri yapılarını temsil etmelidir.

Aşağıdaki index türleri değerlendirilmeli ve ortak bir Index Profile altyapısına bağlanmalıdır:

```text
BTree
BPlusTree
Hash
Inverted
Bitmap
Composite
Prefix
Spatial
Vector
NestedPath
Unique
```

B+ Tree leaf örneği:

```text
KEY_TYPE = UINT
KEY_WIDTH = 3
ENTRY_COUNT = 3

01 00 00 | 01
00 01 00 | 04
00 00 01 | 06
```

Her entry:

```text
KEY | RECORD_REFERENCE
```

Common key type ve width metadata'da bulunduğu için her key'in başında tekrar TYPE veya LENGTH bulunmaz.

Variable-width key'ler için offset table veya length-prefixed entries kullanılabilir.

IndexDDM şunları desteklemelidir:

- Internal nodes.
- Leaf nodes.
- Node splitting.
- Node merging.
- Root replacement.
- Range scans.
- Duplicate keys.
- Unique keys.
- Composite keys.
- Prefix compression.
- Posting lists.
- Stable record references.
- Index checksums.
- Index versioning.
- Transaction visibility.
- Recovery.

Little-endian byte dizilerini doğrudan lexicographic şekilde karşılaştırarak integer sıralaması yapma.

Comparator mantıksal veri tipini anlamalıdır.

Aynı UINT değerinin farklı fiziksel genişlikleri mantıksal olarak eşit kabul edilmelidir.

Örnek:

```text
01
01 00
01 00 00
```

Bunların tamamı UINT 1 değeridir.

---


# 22. SortedRunDDM

SortedRunDDM LSM-tree ve log-structured storage engine'ler için immutable sorted segment formatıdır.

Mimari:

```text
Mutable MemTable
        |
        v
Immutable MemTable
        |
        v
SortedRunDDM Segment
        |
        v
Compaction
```

Her segment:

```text
RUN_HEADER
DATA_BLOCKS
SPARSE_INDEX
BLOOM_FILTER
BLOCK_STATISTICS
FOOTER
```

içerebilir.

Entry örneği:

```text
KEY_LENGTH | KEY | SEQUENCE | OPERATION
VALUE_TYPE | VALUE_LENGTH | VALUE
```

Key type ortak descriptor'dan alınabilir.

PUT ve DELETE operation'ları desteklenmelidir.

Delete için tombstone kullanılabilir.

Version ordering açıkça tanımlanmalıdır.

Compaction:

- Eski sürümleri birleştirmeli.
- Aktif snapshot'ların ihtiyaç duyduğu sürümleri korumalı.
- Tombstone'ları erken silmemeli.
- Crash-safe olmalı.
- Manifest güncellemesi atomik olmalı.

Read amplification, write amplification ve space amplification benchmark'ları hazırlanmalıdır.

---


# 23. JournalDDM

JournalDDM, DDM DB'nin crash recovery ve durability altyapısı için kullanılmalıdır.

Append-only framed journal records kullan.

Örnek:

```text
LSN | TX_ID | OPERATION | LENGTH | PAYLOAD | CHECKSUM
```

Operation türleri:

```text
BEGIN
INSERT
UPDATE
DELETE
COMMIT
ABORT
CHECKPOINT
PAGE_UPDATE
COMPENSATION
```

Basitleştirilmiş binary fragment:

```text
64 00 00 | 07 | 01 | 00 00
65 00 00 | 07 | 02 | 05 00 | 2A 03 01 00 14
66 00 00 | 07 | 03 | 00 00
```

Gerçek implementation'da:

- Record framing.
- Journal version.
- Transaction identity.
- Target record veya page identity.
- Undo ve redo bilgileri.
- Checksums.
- Truncated record detection.
- Segment sequence.
- Flush ordering.

kesin olarak tanımlanmalıdır.

JournalDDM tek başına transaction garantisi vermez.

Recovery algoritması, transaction manager, durable commit policy ve işletim sistemi flush davranışıyla birlikte tasarlanmalıdır.

---


# 24. EventDDM

EventDDM uygulamanın mantıksal olaylarını saklar.

JournalDDM ile EventDDM birbirinden ayrılmalıdır.

JournalDDM fiziksel veya logical database recovery amaçlıdır.

EventDDM domain event history amaçlıdır.

Örnek:

```text
InitialValue = 100
ValueAdded   = 20
ValueRemoved = 5
```

Binary event fragment:

```text
EVENT_ID | OBJECT_REF | TYPE | LENGTH | VALUE

01 01 03 01 00 64
02 01 03 01 00 14
03 01 03 01 00 05
```

Event payload type event schema'da önceden belirlenmişse TYPE tekrar edilmemelidir.

EventDDM:

- Event ordering.
- Event ID.
- Aggregate identity.
- Timestamp.
- Event schema version.
- Snapshot.
- Replay.
- Idempotency metadata.
- Retention policy.

destekleyebilmelidir.

Replay sırasında rastgele harici yan etkiler oluşmamalıdır.

---


# 25. GraphDDM

GraphDDM veriyi nesne grafiği olarak temsil etmelidir.

Object'ler birbirine referans verebilmeli ve cyclic graph desteklenmelidir.

```text
OBJECT 01 -> OBJECT 02
OBJECT 02 -> OBJECT 01

OBJECT 01 -> OBJECT 03
OBJECT 02 -> OBJECT 03
```

Object Registry:

```text
01 = Object A
02 = Object B
03 = Shared Object C
```

Edge Registry:

```text
01 = FRIEND
02 = MEMBER_OF
```

Edge payload:

```text
01 01 02
02 01 01
01 02 03
02 02 03
```

Entry:

```text
SOURCE_REF | EDGE_TYPE | TARGET_REF
```

GraphDDM aşağıdaki özellikleri değerlendirmelidir:

- Directed edges.
- Undirected edges.
- Edge properties.
- Node properties.
- Shared object identity.
- Cyclic references.
- Adjacency lists.
- Adjacency blocks.
- CSR/CSC-style layouts.
- Reverse adjacency index.
- Graph traversal.
- Referential integrity.
- Deleted object policy.
- Lazy reference resolution.
- Garbage collection.

Decoder cyclic graph oluşturabilmek için önce object identity'leri oluşturabilir, ardından referansları resolve edebilir.

Reference çözümleme recursive stack exhaustion oluşturmamalıdır.

---


# 31. SparseDDM

SparseDDM büyük bölümünde default veya boş değer bulunan veri yapıları için geliştirilmelidir.

Örnek:

```text
[0, 0, 0, 256, 0, 0, 0, 1000, 0, 0]
```

Descriptor:

```text
TYPE = UINT
VALUE_WIDTH = 2
LOGICAL_COUNT = 10
STORED_COUNT = 2
DEFAULT_VALUE = 0
```

Payload:

```text
03 00 | 00 01
07 00 | E8 03
```

Her entry:

```text
INDEX | VALUE
```

SparseDDM şu alt düzenleri değerlendirmelidir:

```text
COORDINATE
BITMAP
CSR
CSC
RUN_BASED
DEFAULT_EXCEPTIONS
SPARSE_TENSOR
```

DEFAULT VALUE ile MISSING VALUE ve NULL birbirinden ayrılmalıdır.

Sparse encoding yalnızca gerçek alan kazancı sağladığı durumlarda seçilmelidir.

Optimizer density, index width ve VALUE width üzerinden maliyet analizi yapmalıdır.

---


# 32. TimeSeriesDDM

TimeSeriesDDM zamanla ilişkili ölçümleri ve olayları optimize etmelidir.

Örnek:

```text
Timestamp   Value

1000        20
1060        21
1120        25
1180        22
```

Descriptor:

```text
TIME_UNIT = SECOND
BASE_TIMESTAMP = 1000
INTERVAL = 60
COUNT = 4
VALUE_TYPE = UINT
VALUE_WIDTH = 1
```

Value payload:

```text
14 15 19 16
```

Timestamp:

```text
timestamp(i) = base + i * interval
```

Düzensiz zaman aralıkları için delta kullanılabilir:

```text
BASE = 1000
DELTAS = [60, 70, 60]
```

TimeSeriesDDM:

- Fixed interval.
- Irregular interval.
- Delta timestamps.
- Delta-of-delta timestamps.
- Time partitioning.
- Time range queries.
- Block statistics.
- Out-of-order insertion.
- Retention.
- Downsampling.
- Missing samples.
- Multiple measurements.
- Adaptive integer width.
- Floating-point compression.

özelliklerini değerlendirmelidir.

Timestamp birimi ve epoch metadata'sı açıkça tanımlanmalıdır.

Signed timestamp ve pre-epoch değerleri desteklenmelidir.

---


# 33. TensorDDM

TensorDDM çok boyutlu sayısal veri yapıları için geliştirilmelidir.

Element type ile fiziksel width birbirinden ayrılmalıdır.

Örnek matrix:

```text
1  256   2
3  1000  4
```

Descriptor:

```text
ELEMENT_TYPE = UINT
ELEMENT_WIDTH = 2
RANK = 2
SHAPE = [2, 3]
LAYOUT = ROW_MAJOR
```

Payload:

```text
01 00 00 01 02 00
03 00 E8 03 04 00
```

TensorDDM aşağıdaki layout'ları destekleyebilmelidir:

```text
ROW_MAJOR
COLUMN_MAJOR
STRIDED
TILED
BLOCK_ADAPTIVE
SPARSE
RAGGED
```

Her tile farklı fiziksel width kullanabilir.

Mantıksal element type değişmemelidir.

Tensor metadata'sı aşağıdaki bilgileri içerebilir:

- Shape.
- Rank.
- Stride.
- Element type.
- Element width.
- Layout.
- Alignment.
- Quantization metadata.
- Scale.
- Zero point.
- Tile shape.
- Sparse index.
- Compression.

Tensor shape çarpımları ve stride hesapları güvenli arithmetic ile yapılmalıdır.

DDM arbitrary-width integer'ları saklayabilse de donanımın bütün genişlikleri doğrudan işleyebileceği varsayılmamalıdır.

GPU interoperability ayrı bir fiziksel uyumluluk katmanı olmalıdır.

---


# 43. DDM Database Engine — Genel vizyon

DDM DB bağımsız bir veritabanı motoru olmalıdır.

DDM DB yalnızca büyük bir StandardDDM dosyasını açıp bütün kayıtları RAM'e yükleyen bir kütüphane olmamalıdır.

Gerçek database engine mimarisine sahip olmalıdır.

```text
DDM DATABASE
    |
    +-- Query Layer
    |     Parser
    |     Binder
    |     Optimizer
    |     Planner
    |     Executor
    |
    +-- Transaction Layer
    |     Transaction Manager
    |     Lock Manager
    |     MVCC
    |     Recovery
    |
    +-- Catalog Layer
    |     Databases
    |     Tables
    |     Schemas
    |     Indexes
    |     Functions
    |
    +-- Storage Engines
    |     Row Engine
    |     Columnar Engine
    |     Key-Value Engine
    |     LSM Engine
    |     Graph Engine
    |     Time-Series Engine
    |
    +-- Storage Foundation
          Page Manager
          Record Manager
          Buffer Pool
          Journal
          Free Space Manager
          File Manager
```

DDM DB, DDM Core'un mantıksal tip sistemini değiştirmemelidir.

DDM DB için ayrıca UINT8, UINT16, INT64 gibi yeni mantıksal tipler oluşturma.

Bir tablo fiziksel storage profile seçebilmelidir.

---


# 44. Database Catalog

Database Catalog kalıcı ve versioned olmalıdır.

Aşağıdaki metadata tutulmalıdır:

```text
DATABASE_ID
TABLE_ID
TABLE_NAME
SCHEMA_ID
SCHEMA_VERSION
STORAGE_ENGINE
ROOT_REFERENCE
INDEX_REFERENCES
CONSTRAINTS
STATISTICS
```

Catalog'un kendisi SchemaDDM, RowPageDDM veya başka uygun DDM profilleri kullanabilir.

System Catalog içerisinde aşağıdaki kavramlar bulunmalıdır:

```text
Databases
Namespaces
Tables
Columns
Logical types
Physical layouts
Indexes
Constraints
Sequences
Transactions
Functions
Views
Permissions
Statistics
```

Catalog değişiklikleri transaction-safe olmalıdır.

Database crash sonrası catalog ve data storage arasında tutarsızlık oluşmamalıdır.

---


# 45. DDM DB storage engines

## 45.1. Row Storage Engine

Temel storage profile:

```text
RowPageDDM
```

OLTP kullanımına optimize edilmelidir.

Destek:

```text
INSERT
UPDATE
DELETE
POINT LOOKUP
RANGE SCAN
PRIMARY INDEX
SECONDARY INDEX
```

## 45.2. Columnar Storage Engine

Temel storage profile:

```text
ColumnarDDM
```

OLAP, aggregation ve analytical scan için optimize edilmelidir.

Destek:

```text
Column projection
Predicate pushdown
Vectorized execution
Row groups
Dictionary encoding
Zone maps
Delta updates
Compaction
```

## 45.3. Key-Value Storage Engine

Temel storage profile:

```text
KeyValueDDM
```

Exact lookup ve düşük latency hedeflemelidir.

## 45.4. LSM Storage Engine

Temel storage profile:

```text
SortedRunDDM
JournalDDM
```

Write-heavy sistemlere optimize edilmelidir.

MemTable, immutable segments, Bloom filters ve compaction kullanılabilir.

## 45.5. Graph Storage Engine

Temel storage profile:

```text
GraphDDM
IndexDDM
```

Node, edge ve relationship traversal için kullanılmalıdır.

## 45.6. Time-Series Storage Engine

Temel storage profile:

```text
TimeSeriesDDM
ColumnarDDM
```

Timestamp range query, retention ve time partitioning desteklemelidir.

## 45.7. Hybrid storage

Bir database içerisindeki farklı tablolar farklı storage engine kullanabilmelidir.

Örneğin:

```text
users         -> RowPageDDM
analytics     -> ColumnarDDM
sessions      -> KeyValueDDM
event_logs    -> SortedRunDDM
relationships -> GraphDDM
measurements  -> TimeSeriesDDM
attachments   -> BlobDDM
```

İlk sürümde bütün storage engine'lerin transaction desteğini aynı anda tamamlamak zorunda değilsin.

Ancak ortak storage interface ve transaction sözleşmesini baştan doğru tasarla.

Desteklenmeyen cross-engine transaction işlemleri sessizce eksik atomicity ile gerçekleştirilmemelidir.

---


# 46. Page Manager

Page Manager disk tabanlı fiziksel page'lerin yönetiminden sorumludur.

Görevleri:

```text
Allocate page
Read page
Write page
Free page
Extend file
Validate checksum
Resolve page identity
Manage page generation
Track free space
```

Page ID fiziksel offset ile aynı olmak zorunda değildir.

Page directory veya page mapping kullanılarak relocation desteklenebilir.

Page types:

```text
DATA_PAGE
INDEX_PAGE
OVERFLOW_PAGE
CATALOG_PAGE
FREE_PAGE
LOB_PAGE
MANIFEST_PAGE
```

Page allocation ve free-space yönetimi crash-safe olmalıdır.

Page reuse sırasında stale reference riskini azaltmak için generation kullanılabilir.

Torn page, partial write ve checksum mismatch durumları ele alınmalıdır.

---


# 47. Record Manager

Record Manager mantıksal kayıt kimlikleri ve fiziksel saklama konumlarından sorumludur.

Destek:

```text
INSERT RECORD
UPDATE RECORD
DELETE RECORD
READ RECORD
RELOCATE RECORD
SCAN RECORDS
RESOLVE RECORD_ID
```

Stable record identity oluştur.

Örnek:

```text
RecordID
    Logical object identity

PhysicalLocation
    File / Segment
    Page ID
    Slot ID
    Generation
```

Record büyüdüğünde başka page'e taşınabilir.

Index'lerin ve referansların bozulmaması için mantıksal kayıt kimliği korunmalıdır.

Row schema ve physical layout version ayrı yönetilmelidir.

---


# 48. Buffer Pool ve Cache

DDM DB bütün verileri RAM'e yüklemek zorunda olmamalıdır.

Buffer Pool disk page'lerini bellekte yönetmelidir.

Özellikler:

```text
Page frames
Pin / unpin
Dirty page tracking
Eviction policy
Prefetch
Background flushing
Memory budget
Read-ahead
```

LRU, CLOCK veya uygun alternatif replacement algoritmalarını değerlendir.

Cache kategorileri:

```text
Page cache
Schema cache
Catalog cache
Index cache
Decoded value cache
Query plan cache
Column block cache
```

Cache invalidation açık bir modele dayanmalıdır.

Dirty page flush işlemi WAL ordering kurallarını ihlal etmemelidir.

---


# 49. Transaction System

DDM DB gerçek transaction altyapısına sahip olmalıdır.

Transaction lifecycle:

```text
BEGIN
ACTIVE
PREPARE, if required
COMMIT
ABORT
RECOVERY
```

ACID özellikleri:

```text
Atomicity
Consistency
Isolation
Durability
```

Her özelliğin hangi mekanizmayla sağlandığını ayrıntılı belgeleyin.

Özellikle:

- Birden fazla record mutation.
- Record ve index güncellemesi.
- Catalog mutation.
- Constraint enforcement.
- Crash sırasında incomplete transaction.
- Rollback.
- Savepoints.
- Commit failure.
- Disk full.
- Interrupted write.

senaryolarını test et.

Cross-engine transaction gerekiyorsa ortak transaction coordinator tasarla.

Her storage engine'in commit ve rollback kontratı açık olmalıdır.

---


# 50. WAL ve Recovery

DDM DB JournalDDM tabanlı Write-Ahead Logging kullanabilir.

Temel kural:

Kalıcı data page'e bir değişiklik yazılmadan önce o değişikliğin gerekli WAL kaydı durable hale getirilmelidir.

Commit cevabı, seçilen durability politikası gereğince commit record durable olmadan verilmemelidir.

Recovery:

```text
Open database
    |
Read recovery metadata
    |
Validate journal
    |
Identify relevant transactions
    |
Redo required operations
    |
Undo or discard incomplete work
    |
Restore consistency
```

Seçilen recovery algoritmasına göre undo/redo veya copy-on-write tabanlı recovery kullanılabilir.

Steal/no-steal ve force/no-force buffer policy kararlarını belgeleyin.

Gerekirse ARIES benzeri recovery yaklaşımlarını değerlendir.

Checkpoint:

```text
Checkpoint LSN
Active transactions
Dirty pages
Durable state information
```

içerebilir.

WAL rotation ve truncation ancak eski kayıtların recovery, snapshot veya replication için gerekli olmadığı doğrulandıktan sonra yapılmalıdır.

Crash recovery testlerinde işlem her olası yazma sınırında kesilebilmelidir.

---


# 51. MVCC ve Concurrency

DDM DB birden fazla okuyucu ve yazıcıyı yönetebilmelidir.

MVCC uygulanacaksa her record version aşağıdaki metadata'nın uygun alt kümesini taşıyabilir:

```text
BEGIN_VERSION
END_VERSION
CREATING_TRANSACTION
DELETING_TRANSACTION
PREVIOUS_VERSION_REF
```

Snapshot visibility kuralları kesin olarak tanımlanmalıdır.

Isolation seviyelerini ayrı ayrı değerlendir:

```text
READ COMMITTED
SNAPSHOT ISOLATION
SERIALIZABLE
```

Snapshot isolation ile serializable isolation aynı şey değildir.

Write skew, phantom reads, lost update ve dirty read gibi concurrency anomalilerini test et.

Concurrency altyapısı:

```text
Transaction locks
Row locks
Page latches
Index latches
Deadlock detection
Lock timeout
Version visibility
```

içerebilir.

MVCC eski version'ların sonsuza kadar tutulmasını gerektirmemelidir.

Vacuum veya garbage collection aktif snapshot'ların ihtiyaç duyduğu version'ları korumalıdır.

---


# 52. DDM DB Index Engine

Database index sistemi IndexDDM üzerine kurulmalıdır.

Desteklenen logical index türleri:

```text
PRIMARY
SECONDARY
UNIQUE
COMPOSITE
NESTED_PATH
FULL_TEXT
RANGE
HASH
BITMAP
```

Örnek nested path index:

```text
profile.address.city
```

DDM'nin nested veri modeli database içerisinde korunmalıdır.

Index key'leri arbitrary-precision INT ve UINT desteklemelidir.

Physical width farklılıkları logical equality'yi değiştirmemelidir.

Bir kayıt güncellendiğinde:

1. Eski index key belirlenir.
2. Yeni index key hesaplanır.
3. Constraint'ler kontrol edilir.
4. İlgili index entry'leri güncellenir.
5. Record mutation ve index mutation aynı transaction içinde yönetilir.

Index stale durumda bırakılmamalıdır.

Index rebuilding, online veya offline index creation ve recovery kuralları tanımlanmalıdır.

---


# 53. DDM Query Language

DDM DB için SQL benzeri veya uygun bağımsız DDM Query Language geliştir.

Query Language, DDM'nin mantıksal type sistemiyle doğrudan uyumlu olmalıdır.

Örnek:

```sql
CREATE TABLE users (
    id UINT WIDTH 3 GROW,
    name STRING VARIABLE,
    age UINT WIDTH 1,
    balance INT VARIABLE,

    PRIMARY KEY (id)
)
USING ROW_PAGE;
```

Bu sözdizimi başlangıç önerisidir.

`WIDTH` bir Type ID seçimi değildir.

`UINT WIDTH 3` ve `UINT WIDTH 8` aynı mantıksal UINT tipidir.

Columnar örneği:

```sql
CREATE TABLE analytics (
    event_id UINT ADAPTIVE,
    timestamp TIMESTAMP,
    event_name STRING DICTIONARY,
    duration UINT ADAPTIVE
)
USING COLUMNAR;
```

Desteklenecek temel işlemler:

```text
CREATE TABLE
ALTER TABLE
DROP TABLE
INSERT
UPDATE
DELETE
SELECT
CREATE INDEX
DROP INDEX
BEGIN
COMMIT
ROLLBACK
```

Query language aşağıdaki özellikleri değerlendirmelidir:

- Nested path access.
- LIST operations.
- MAP operations.
- NULL checks.
- MISSING checks.
- Type predicates.
- Arithmetic.
- Comparison.
- Sorting.
- Grouping.
- Aggregation.
- Joins.
- Subqueries.
- Parameterized statements.
- Prepared statements.
- Query limits.
- Transactions.
- Schema introspection.
- Explain plans.

Örnek nested query:

```sql
SELECT
    name,
    profile.address.city,
    inventory.item_id
FROM users
WHERE
    tags CONTAINS 'premium'
    AND balance > 1000;
```

NULL ve MISSING sorgu semantiği birbirinden ayrılmalıdır.

---


# 54. Query Parser, Binder ve Planner

Query işlemleri aşağıdaki aşamalardan geçmelidir:

```text
Lexer
Parser
Abstract Syntax Tree
Binder
Semantic Validation
Logical Plan
Optimizer
Physical Plan
Executor
```

Binder:

- Table resolution.
- Column resolution.
- Nested path resolution.
- Function resolution.
- Type checking.
- Schema validation.

gerçekleştirmelidir.

Logical plan:

```text
Scan
Filter
Projection
Join
Aggregate
Sort
Limit
```

gibi operator'ları temsil edebilir.

Physical plan:

```text
SequentialScan
IndexScan
ColumnarScan
HashJoin
NestedLoopJoin
MergeJoin
HashAggregate
SortAggregate
```

gibi storage-aware operator'lar seçebilir.

Optimizer:

```text
Predicate pushdown
Projection pruning
Index selection
Join ordering
Constant folding
Partition pruning
Cost estimation
```

uygulayabilir.

Plan kararları gerçek statistics ve ölçümler üzerinden verilmelidir.

---


# 55. Query Executor

Executor bütün verileri tek seferde materialize etmek zorunda olmamalıdır.

Aşağıdaki execution modellerini değerlendir:

```text
Iterator-based execution
Batch execution
Vectorized execution
Streaming execution
```

Row engine için record batch, columnar engine için column vector kullanımı mümkün olmalıdır.

Arbitrary-width integer işlemleri:

- Küçük değerlerde native fast path.
- Büyük değerlerde arbitrary-precision fallback.
- Checked aggregation.
- Safe comparison.

kullanmalıdır.

Örneğin SUM sonucunun kaynak sütun genişliğine sığması zorunlu değildir.

```text
Column element:
    UINT WIDTH = 1

SUM result:
    UINT WIDTH = 5
```

Sonuç yine UINT'tir.

Aggregate işlemleri overflow nedeniyle sessizce yanlış sonuç üretmemelidir.

---


# 56. Database constraints ve schema evolution

Desteklenecek constraint'ler:

```text
PRIMARY KEY
UNIQUE
NOT NULL
CHECK
FOREIGN KEY
DEFAULT
```

Arbitrary-precision integer constraint'leri fiziksel storage width ile karıştırılmamalıdır.

Bir UINT field'ın fiziksel genişliğinin 3 byte olması, mantıksal olarak maksimum değerinin 16.777.215 olmak zorunda olduğu anlamına gelmez; growth policy bunu belirler.

Schema migration:

```text
ADD FIELD
REMOVE FIELD
RENAME FIELD
CHANGE CONSTRAINT
CHANGE LOGICAL TYPE
CHANGE PHYSICAL WIDTH
CHANGE ENCODING
CHANGE STORAGE PROFILE
```

işlemlerini ayırt etmelidir.

Bazı migration'lar metadata-only olabilir.

Bazıları record rewrite veya index rebuild gerektirebilir.

Online migration uygulanacaksa eski ve yeni layout'ların concurrent erişim ve transaction kuralları tanımlanmalıdır.

---


# 57. Database dosya organizasyonu

DDM DB tek dosyalı veya çok dosyalı çalışma modlarına sahip olabilir.

## Tek dosyalı mode

```text
database.ddmdb

    Database Header
    Catalog
    Table storage sections
    Index sections
    Overflow sections
    Manifest
```

Journal gerekiyorsa ayrı durable dosyada veya özel crash-safe segment içerisinde bulunabilir.

## Çok dosyalı mode

```text
database/
    manifest
    catalog
    data segments
    index segments
    journal segments
    overflow segments
```

Bütün bileşenler uygun DDM profilleri kullanabilir.

Dosya uzantıları ve fiziksel directory düzeni specification sırasında belirlenmelidir.

Önerilen `.ddm` ve `.ddmdb` uzantıları kesinleşmiş zorunlu standartlar değildir.

File extension tek başına format tanıma için kullanılmamalıdır. Magic ve header doğrulanmalıdır.

---


# 58. Database maintenance

Aşağıdaki bakım işlemlerini tasarla:

```text
CHECKPOINT
VACUUM
COMPACT
REINDEX
ANALYZE
VERIFY
BACKUP
RESTORE
RECOVER
```

Vacuum:

- Eski record version'larını temizlemeli.
- Aktif snapshot'ları korumalı.
- Free space'i geri kazanabilmeli.

Compaction:

- Fragmentation azaltmalı.
- SortedRun segmentlerini birleştirebilmeli.
- Column delta'larını birleştirebilmeli.
- Crash-safe olmalı.

Backup:

- Consistent snapshot üretmeli.
- Incremental backup destekleyebilmeli.
- ImmutableDDM ve DeltaDDM'den yararlanabilmeli.
- Integrity verification yapabilmeli.

Restore:

- Database version kontrolü.
- Manifest verification.
- Missing segment detection.
- Journal replay, gerekiyorsa.
- Catalog ve index consistency kontrolü.

gerçekleştirmelidir.

---
