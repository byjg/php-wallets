---
sidebar_position: 1
---

# Getting Started

## Installation

Install the package via Composer:

```bash
composer require byjg/wallets
```

## Database Setup

This library requires a MySQL database. The schema is `db/base.sql` plus the migrations in
`db/migrations/up` (check constraints, ledger immutability trigger, checksum v2 columns and
the outbox table). `base.sql` alone is not enough: apply the migrations too.

The simplest way is [ByJG Migration](https://opensource.byjg.com/docs/php/migration)
(`composer require byjg/migration`), which runs both. On a new database:

```bash
vendor/bin/migrate reset -c mysql://user:pass@localhost/dbname -p vendor/byjg/wallets/db
```

`reset` drops and recreates the database; on a database created this way, apply later migrations
with `vendor/bin/migrate up -c mysql://user:pass@localhost/dbname -p vendor/byjg/wallets/db`.

## Quick Start Example

```php
use ByJG\Wallets\Service\WalletService;
use ByJG\Wallets\Service\WalletTypeService;
use ByJG\Wallets\Service\TransactionService;
use ByJG\Wallets\Entity\TransactionEntity;
use ByJG\Wallets\Entity\WalletEntity;
use ByJG\Wallets\Entity\WalletTypeEntity;
use ByJG\Wallets\Repository\WalletRepository;
use ByJG\Wallets\Repository\WalletTypeRepository;
use ByJG\Wallets\Repository\TransactionRepository;
use ByJG\Wallets\DTO\TransactionDTO;
use ByJG\AnyDataset\Db\DatabaseExecutor;
use ByJG\AnyDataset\Db\Factory;

// Create database connection
$dbExecutor = DatabaseExecutor::using(Factory::getDbInstance('mysql://user:pass@localhost/dbname'));

// Initialize repositories
$walletTypeRepo = new WalletTypeRepository($dbExecutor, WalletTypeEntity::class);
$transactionRepo = new TransactionRepository($dbExecutor, TransactionEntity::class);
$walletRepo = new WalletRepository($dbExecutor, WalletEntity::class);

// Initialize services
$walletTypeService = new WalletTypeService($walletTypeRepo);
$transactionService = new TransactionService($transactionRepo, $walletRepo);
$walletService = new WalletService($walletRepo, $walletTypeService, $transactionService);

// Create a wallet type (e.g., USD)
$walletType = new WalletTypeEntity();
$walletType->setWalletTypeId('USD');
$walletType->setName('US Dollar Wallet');
$walletTypeService->update($walletType);

// Create a wallet for a user with an initial balance of $100.00 (10000 cents)
$walletId = $walletService->createWallet('USD', 'user-123', 10000, 2);

// Add funds: $50.00 (5000 cents)
$dto = TransactionDTO::create($walletId, 5000)
    ->setDescription('Deposit from bank account')
    ->setCode('DEP');
$transactionService->addFunds($dto);

// Withdraw funds: $30.00 (3000 cents)
$dto = TransactionDTO::create($walletId, 3000)
    ->setDescription('Purchase payment')
    ->setCode('PMT');
$transactionService->withdrawFunds($dto);

// Get wallet balance
$wallet = $walletService->getById($walletId);
echo "Available balance: " . ($wallet->getAvailable() / 100) . " USD\n";
// Output: Available balance: 120 USD
```

## Core Concepts

### Scale and Integer Storage

All monetary amounts are stored as **integers** (BIGINT) representing the smallest currency unit (e.g., cents for USD). The `scale` parameter determines how many decimal places:

- `scale = 2`: Values in cents (1 USD = 100 cents)
- `scale = 0`: Values in whole units (cryptocurrencies)
- `scale = 3`: Values in thousandths (some currencies)

**Example:**
```php
// Create wallet with scale=2 (cents)
$walletId = $walletService->createWallet('USD', 'user-123', 10000, 2);
// 10000 represents $100.00

// Create crypto wallet with scale=8
$cryptoWalletId = $walletService->createWallet('BTC', 'user-123', 100000000, 8);
// 100000000 represents 1.00000000 BTC
```

### Balance Components

Each wallet maintains three balance components:

- **balance**: Total funds in the wallet
- **reserved**: Funds held for pending transactions (blocked/reserved)
- **available**: Funds available for use (`balance - reserved`)

### Transaction Types

- **B** (Balance): Initial balance or reset
- **D** (Deposit): Add funds immediately
- **W** (Withdraw): Remove funds immediately
- **DB** (Deposit Blocked): Reserve funds for future deposit (pending)
- **WB** (Withdraw Blocked): Reserve funds for future withdrawal (pending)
- **R** (Reject): Reject/reverse a reserved transaction

## Next Steps

- [Wallet Management](wallet-management.md) - Learn how to create and manage wallets
- [Transaction Operations](transaction-operations.md) - Understanding transaction types
- [Reserved Funds](reserved-funds.md) - Working with pending transactions
- [Extending Entities](extending-entities.md) - Add custom fields to wallets and transactions
