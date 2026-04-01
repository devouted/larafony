# 🎭 Larafony

> *"Bo po co wybierać, skoro można mieć oba?"*

**Larafony** to rewolucyjny framework PHP, który łączy potęgę Laravela z elegancją Symfony — tworząc coś, czego nikt nie prosił, ale wszyscy potrzebowali.

![PHP](https://img.shields.io/badge/PHP-8.4+-purple)
![License](https://img.shields.io/badge/license-WTFPL-green)
![Stability](https://img.shields.io/badge/stability-¯%5C__\(ツ\)__%2F¯-yellow)
![Tests](https://img.shields.io/badge/tests-sometimes%20pass-orange)

---

## ✨ Funkcjonalności

### 🧙 Eloqutrine ORM
Połączenie Eloquent i Doctrine. Twoje modele dziedziczą po obu jednocześnie. Czy to działa? Technicznie tak. Czy powinno? Absolutnie nie.

```php
class User extends EloquentModel implements DoctrineEntity
{
    // Framework sam zdecyduje, którego ORM-a użyć.
    // Zależy od fazy księżyca.
    // (Nazwa wygrała głosowaniem 4:2 nad "Doctrequent". Dwa głosy
    //  przeciw należały do tego samego programisty z dwóch kont. Typowe.)
}
```

### 🎨 Twig-Blade — system szablonów
Dlaczego uczyć się jednego systemu szablonów, skoro możesz nie rozumieć dwóch naraz?

```php
// Tak, to jest poprawny szablon Larafony
@extends('twig::base.html.blade.twig.php')

{% block content %}
    @foreach($users as $user)
        {{ user.name | upper }} — @{{ strtoupper($user->name) }}
        {{-- oba zapisy robią to samo, ale w różnych wymiarach --}}
    @endforeach
{% endblock %}
```

### 🛣️ Podwójny Routing
Każda trasa jest rejestrowana zarówno w stylu Laravela, jak i Symfony. Konflikty rozwiązywane są przez losowanie.

```php
// routes/web.php.yaml.php
Route::get('/home', [HomeController::class, 'index']);

# Ten sam plik, 3 linijki niżej:
home:
    path: /home
    controller: App\Controller\HomeController::index

// Larafony inteligentnie* wybierze jedną z tras
// * definicja "inteligentnie" może się różnić
```

### 💉 Podwójny Kontener DI
Serwisy rejestrowane są w kontenerze Laravela I Symfony jednocześnie. Dependency Injection nigdy nie było tak zdezorientowane.

```php
// Czy to Service Provider czy CompilerPass? Tak.
class AppServiceCompilerProvider extends ServiceProvider implements CompilerPassInterface
{
    public function register(): void { /* Laravel */ }
    public function process(ContainerBuilder $container): void { /* Symfony */ }
    // Oba są wywoływane. Kolejność? Niespodzianka!
}
```

### 🗄️ Migracje Podwójne
Każda migracja generuje się w formacie Laravela i Doctrine jednocześnie. Baza danych dostaje podwójną dawkę ALTER TABLE.

```php
// Jedna komenda, dwa formaty, trzy problemy
php larafony make:migration:diff create_users_table
```

### 🧪 ArtiFlex Console
Połączenie Artisan i Symfony Console. Komendy akceptują zarówno `php artisan` jak i `php bin/console`. Albo nasz autorski:

```bash
php please serve          # bo "artisan serve" brzmiało zbyt pewnie
php please migrate        # z magicznym słowem działa lepiej
php please test --pray    # uruchamia testy z nadzieją w sercu
php please cache:clear --both-of-them
```

### 🔐 GuardSanctum — Autoryzacja
Sanctum + Symfony Security w jednym. Użytkownik jest jednocześnie zalogowany i niezalogowany, dopóki nie sprawdzisz sesji. Kwantowa autoryzacja.

```php
if (Auth::check() && $this->isGranted('ROLE_USER')) {
    // Użytkownik jest zalogowany w obu wymiarach
} else {
    // Kot Schrödingera odmówił dostępu
}
```

### 📦 Bundlery Providerów
Zapomnij o Service Providerach. Zapomnij o Bundlach. Teraz mamy **Bundlery** — hybryda, która rejestruje się sama, czasem dwa razy.

---

## 🚀 Instalacja

```bash
composer create-project larafony/larafony --prefer-chaos

# Lub jeśli lubisz ryzyko:
curl -s https://getlarafony.com/installer | php -- --yolo
```

## 📋 Wymagania

- PHP 8.4+ (potrzebujemy najnowszych bugów)
- Composer 2+ (Composer 1 odmówił współpracy)
- Cierpliwość 100+
- Poczucie humoru (wymagane)
- Znajomość Laravela LUB Symfony (znajomość obu może powodować ból głowy)

## ⚙️ Konfiguracja

Larafony wspiera pliki `.env`, `config/*.php`, `config/packages/*.yaml` i `config/packages/*.xml`. Jednocześnie. Priorytet? Który plik został zapisany jako ostatni wygrywa.

```bash
cp .env.example .env.yaml.xml.json  # tak, wszystkie formaty naraz
php please key:generate --entropy=maximum
```

## 🤝 Współpraca

Pull requesty mile widziane! Prosimy tylko o:

1. Kod musi przechodzić testy (jeśli testy akurat działają)
2. Każdy PR musi zawierać co najmniej jeden easter egg
3. Dokumentacja w minimum 2 językach (PHP i YAML)

## 📜 Licencja

Larafony jest dostępny na licencji **WTFPL** (Do What The F*** You Want To Public License), bo żadna poważna licencja nie chciała nas reprezentować.

---

<p align="center">
  <i>Larafony — bo najlepsze pomysły rodzą się 1 kwietnia 🎪</i>
</p>

<p align="center">
  <sub>Żaden framework nie został skrzywdzony podczas tworzenia tego projektu. Programiści — bez gwarancji.</sub>
</p>
