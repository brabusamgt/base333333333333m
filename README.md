# base333333333333mimport time
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

# ERC20 Transfer event signature
TRANSFER_TOPIC = Web3.keccak(text="Transfer(address,address,uint256)").hex()


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect to Base RPC")

    print("Connected to Base")
    print("Monitoring ERC-20 transfers...\n")

    last_block = w3.eth.block_number

    while True:
        try:
            current_block = w3.eth.block_number

            if current_block > last_block:

                logs = w3.eth.get_logs({
                    "fromBlock": last_block + 1,
                    "toBlock": current_block,
                    "topics": [TRANSFER_TOPIC]
                })

                for log in logs:

                    token = log["address"]
                    from_addr = decode_address(log["topics"][1])
                    to_addr = decode_address(log["topics"][2])
                    value = int(log["data"], 16)

                    print("💸 ERC20 Transfer")
                    print("Token:", token)
                    print("From:", from_addr)
                    print("To:", to_addr)
                    print("Value (raw):", value)
                    print("Tx:", log["transactionHash"].hex())
                    print()

                last_block = current_block

            time.sleep(2)

        except Exception as e:
            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
