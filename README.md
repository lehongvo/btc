# Bitcoin Core Testnet (Docker)

Chạy node Bitcoin testnet local cho wallet-blockchain. Có gettransaction / getrawtransaction, không cần sửa code.

## Chạy

  cd /Users/user/Desktop/btc
  docker compose up -d

Lần đầu sync testnet có thể mất vài giờ. Xem log: docker compose logs -f

## Trong .env của wallet-blockchain

  BTC_RPC_API=http://bitcointestnet:123456789@127.0.0.1:18332

## Kiểm tra RPC

  curl -u bitcointestnet:123456789 --data-binary '{"jsonrpc":"1.0","id":"1","method":"getblockchaininfo","params":[]}' -H "Content-Type: text/plain" http://127.0.0.1:18332/

## Dừng

  docker compose down

Data trong ./data, lần sau up không sync lại từ đầu.
# btc
