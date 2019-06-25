## komodo.raw_transactions

### createrawtransaction(transactions={'': 0}, amounts={'',0.0}):
    The createrawtransaction method creates a transaction, spending
    the given inputs and sending to the given addresses.

    :param transactions: {string, number} a dictinary of txid (string)
        as key and vout (number) as value.
    :param amounts: {string, number} a dictinary of address (string)
        as key and amount (number) as value.
    :return: "transaction" (JSON string) a hex string of the transaction

### decoderawtransaction(hexstring=''):
    The decoderawtransaction method returns a json object representing
    the serialized, hex-encoded transaction.

    :param hexstring: (string, required) the transaction hex string.
    :return: JSON string with the serialized, hex-encoded transaction.

### decodescript(hexstring=''):
    The decodescript method decodes a hex-encoded script.
    :param hexstring: (string)	the hex encoded script

    :return: JSON string containing:
        "asm" (string) the script public key
        "hex" (string) the hex-encoded public key
        "type" (string) the output type
        "reqSigs" (numeric) the required signatures
        "addresses" [ ... ] (array of strings)
        "address" (string) the address
        "p2sh" (string) the script address

### fundrawtransaction(hexstring=''):
    The fundrawtransaction method adds inputs to a transaction
    until it has enough in value to meet its out value.

    :param hexstring: (string, required) the hex string of the
        raw transaction
    :return: JSON string containing:
        "hex" (string) the resulting raw transaction
            (hex-encoded string)
        "fee" (numeric)	the fee added to the transaction
        "changepos" (numeric) the position of the added change
            output, or -1

### getrawtransaction(txid='', verbose=0):
    The getrawtransaction method returns the raw transaction data.

    :param txid: (string, required) the transaction id
    :param verbose: (numeric, optional, default=0) if 0,
        the method returns a string in hex; otherwise, it returns
        a json object
    :return: "data" (JSON string) if verbose is not set, or set to 0,
        the serialized, hex-encoded data for 'txid'.

### sendrawtransaction(hexstring='', allowhighfees=False):
    The sendrawtransction method submits raw transaction
    (serialized, hex-encoded) to local nodes and the network.

    :param hexstring: (string, required) the hex string of the
        raw transaction
    :param allowhighfees: (boolean, optional, default=false)
        whether to allow high fees
    :return: "hex" (JSON string) the transaction hash in hex.

### signrawtransaction(hexstring=''):
    The signrawtransaction method signs inputs for a raw transaction
    (serialized, hex-encoded).

    :param hexstring: (string, required) the transaction hex string
    :return: JSON string containing:
        "hex" (string) the hex-encoded raw transaction with signature(s)
        "complete" (boolean) whether the transaction has a complete set
            of signatures
        "errors"
        "txid" (string) the hash of the referenced, previous transaction
        "vout" (numeric) the index of the output to spend and used as input
        "scriptSig" (string) the hex-encoded signature script
        "sequence" (numeric) the script sequence number
        "error" (string) verification or signing error related to the input

