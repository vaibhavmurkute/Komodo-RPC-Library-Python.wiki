## komodo.disclosure

### z_getpaymentdisclosure(txid='', js_index='', output_index='', message=''):
    The z_getpaymentdisclosure method generates a payment disclosure
    for a given joinsplit output.
    EXPERIMENTAL FEATURE: Payment disclosure is currently DISABLED.

    :param txid: (string, required)
    :param js_index: (string, required)
    :param output_index: (string, required)
    :param message: (string, optional)
    :return: "paymentdisclosure" (string) a hex data string,
        with a "zpd:" prefix

### z_validatepaymentdisclosure(paymentdisclosure=''):
    The z_validatepaymentdisclosure method validates a payment disclosure.

    :param paymentdisclosure: (string, required) hex data string,
        with "zpd:" prefix
    :return: (currently disabled)
