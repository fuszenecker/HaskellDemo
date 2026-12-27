# 📅 HaskellDemo

**Repositorium ad Haskellem demonstrandum.** Hic duo invenies:

1. [`die`](#programma-die), programma parvum sed integrum, quod diem in codicellum brevem convertit et
   codicellum in diem;
2. [commentarios de classibus typorum](#classes-typorum), a `Semigroup` usque ad `Traversable`, cum exemplis
   quae in GHCi ipse temptare potes.

```console
$ die 2020 4 10
Codicellum: BQTFE

$ die BQTFE
Datum: 2020. 4. 10.
```

## Programma `die`

| Iussum | Quid facit |
| --- | --- |
| `die` | diem hodiernum eiusque codicellum monstrat |
| `die <annus> <mensis> <dies>` | diem in codicellum convertit |
| `die <codicellus>` | codicellum in diem convertit |

Litterae minusculae quoque accipiuntur, et signa quae litterae non sunt omittuntur: `bq-tFE` idem valet ac `BQTFE`.

### Quomodo operatur

Dies primum in numerum vertitur, tum numerus litteris A–Z (basi 26) scribitur:

$$
n = \bigl((annus - 1) \cdot 12 + (mensis - 1)\bigr) \cdot 31 + (dies - 1)
$$

| Dies | Codicellus |
| --- | --- |
| 1. 1. 1. | `A` |
| 1. 1. 27. | `BA` |
| 1978. 10. 27. | `BPWKB` |
| 2020. 4. 10. | `BQTFE` |

Omnis mensis 31 dies habere fingitur; itaque codicelli dierum ordinem servant, sed numerus dierum inter
duos codicellos ex eis recte computari non potest. Programma non probat num dies in calendario vere sit.

### Aedificatio

Opus est [GHC et Cabal](https://www.haskell.org/ghcup/).

```sh
cabal build
cabal run die -- 2020 4 10
cabal test          # probationes
cabal bench         # mensurae
./create-package.sh # fasciculus .deb (armhf)
```

### Structura

| Via | Quid continet |
| --- | --- |
| [`library/Die.hs`](library/Die.hs) | conversiones purae: `dateToString`, `stringToDate` |
| [`executable/Main.hs`](executable/Main.hs) | programma ipsum |
| [`test-suite/Main.hs`](test-suite/Main.hs) | probationes (Tasty et Hspec) |
| [`benchmark/Main.hs`](benchmark/Main.hs) | exemplar mensurarum (Criterion) |
| [`packaging/`](packaging) | fasciculus Debianus |
| [`HaskellTypeClasses.gv`](HaskellTypeClasses.gv) | fons imaginis infra positae (Graphviz) |

Bibliotheca errores per `Either String String` reddit, programma argumenta per `readMaybe` legit: ita
nullus numerus male scriptus programma frangit.

# Classes typorum

## Generalia

```haskell
{-# LANGUAGE Haskell2010 #-}
```

```haskell
GHCi> :set -XTypeApplications
GHCi> :type fmap @Maybe
fmap @Maybe :: (a -> b) -> Maybe a -> Maybe b
```

![Classes typorum praecipuae](HaskellTypeClasses.svg)

## Semigroup atque Monoid

```haskell
class Semigroup a where
  (<>) :: a -> a -> a

class Semigroup a => Monoid a where
  mempty :: a
  mappend :: a -> a -> a
  mconcat :: [a] -> a
```

### All et Any

```haskell
newtype All = All {getAll :: Bool}
instance Monoid All

newtype Any = Any {getAny :: Bool}
instance Monoid Any
```

Exampli gratia:

```haskell
GHCi> Any True <> Any True <> Any False
Any {getAny = True}

GHCi> All True <> All True <> All False
All {getAll = False}

GHCi> Sum 10 <> Sum 20 <> Sum 30
Sum {getSum = 60}

GHCi> Product 10 <> Product 20 <> Product 30
Product {getProduct = 6000}

GHCi> mconcat [All True, All True, All False]
All {getAll = False}

GHCi> mconcat [Any True, Any True, Any False]
Any {getAny = True}
```

Monoides monoidum:

```haskell
GHCi> mconcat [Just $ Sum 10, Just $ Sum 20, Just $ Sum 30]
Just (Sum {getSum = 60})

GHCi> mconcat [Just $ Sum 10, Nothing, Just $ Sum 30]
Just (Sum {getSum = 40})

GHCi> mconcat [Just $ Sum 10, mempty, Just $ Sum 30]
Just (Sum {getSum = 40})
```

## Functor

```haskell
class Functor (f :: * -> *) where
  fmap :: (a -> b) -> f a -> f b
  (<$) :: a -> f b -> f a
```

Exampli gratia:

```haskell
GHCi> fmap (*10) [1, 2, 3, 4, 5]
[10,20,30,40,50]

GHCi> 10 <$ [1, 2, 3, 4, 5]
[10,10,10,10,10]

GHCi> fmap (*10) $ Just 20
Just 200

GHCi> 10 <$ Just 0
Just 10
```

Functiones quoque functores sunt:

```haskell
GHCi> fmap (*2) (+10) 5
30
GHCi> (*2) . (+10) $ 5
30
GHCi> :t fmap (*2) (+10)
fmap (*2) (+10) :: Num b => b -> b
```

### Functores functorum

```haskell
GHCi> (fmap . fmap) (+3) $ Just [10]
Just [13]
```

Hic et `Just` et `[]` functores sunt, ergo `fmap` bis applicari licet.
Typus `fmap . fmap` hic videri potest:

```haskell
GHCi> :t (fmap . fmap)
(fmap . fmap) :: (Functor f1, Functor f2) => (a -> b) -> f1 (f2 a) -> f1 (f2 b)
```

## Applicativus functor

```haskell
class Functor f => Applicative (f :: * -> *) where
  pure :: a -> f a
  (<*>) :: f (a -> b) -> f a -> f b
  liftA2 :: (a -> b -> c) -> f a -> f b -> f c
  (*>) :: f a -> f b -> f b
  (<*) :: f a -> f b -> f a
```

Exampli gratia:

```haskell
GHCi> :set -XTupleSections

GHCi> [(*3), (*4), (*5)] <*> [1, 2, 3]
[3,6,9,4,8,12,5,10,15]

GHCi> [(,'a'), (,'b'), (,'c')] <*> [1, 2, 3]
[(1,'a'),(2,'a'),(3,'a'),(1,'b'),(2,'b'),(3,'b'),(1,'c'),(2,'c'),(3,'c')]
```

### Constructor

```haskell
GHCi> data MyData = MyData Int String deriving Show

GHCi> MyData <$> Just 10 <*> Just "X"
Just (MyData 10 "X")

GHCi> MyData <$> Right 100 <*> Right "C"
Right (MyData 100 "C")

GHCi> MyData <$> Right 1000 <*> Left "Error."
Left "Error."
```

## Monad (latine: monas)

```haskell
class Applicative m => Monad (m :: * -> *) where
  (>>=) :: m a -> (a -> m b) -> m b
  (>>) :: m a -> m b -> m b
  return :: a -> m a
  fail :: String -> m a
```

## Foldable

```haskell
class Foldable (t :: * -> *) where
  fold :: Monoid m => t m -> m
  foldMap :: Monoid m => (a -> m) -> t a -> m
  foldr :: (a -> b -> b) -> b -> t a -> b
```

Foldable Monoide utitur, i.e.:

```haskell
GHCi> foldMap Product [1, 2, 3, 4]
Product {getProduct = 24}

GHCi> foldMap All [True, False, True]
All {getAll = False}
```

`foldr` et `foldl` utatur si operator colligens non est commutativus, e.g. (-), (^).

## Traversable

Saepe in circumiectum monadis utimur, nam monas (sic!) quoque applicativa est.

```haskell
class (Functor t, Foldable t) => Traversable (t :: * -> *) where
  traverse :: Applicative f => (a -> f b) -> t a -> f (t b)
  sequenceA :: Applicative f => t (f a) -> f (t a)
  mapM :: Monad m => (a -> m b) -> t a -> m (t b)
  sequence :: Monad m => t (m a) -> m (t a)
```

```haskell
GHCi> fmap Just [1, 2, 3]
[Just 1,Just 2,Just 3]

GHCi> sequenceA  [Just 1, Just 2, Just 3]
Just [1,2,3]

-- getLine :: IO String
GHCi> sequence [getLine, getLine]
Salve
munde
["Salve","munde"]
```

## Licentia

[MIT](LICENSE.md)
