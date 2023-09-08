- [1. Request API key](#1-request-api-key)
- [2. Collect the students' IDs and addresses](#2-collect-the-students-ids-and-addresses)
- [3. Get \& set up the Smileycoin CLI](#3-get--set-up-the-smileycoin-cli)
- [4. Reward students](#4-reward-students)
- [5. Check funds](#5-check-funds)


# 1. Request API key

First, if you want to use Smileycoins, you need to request an API key from the OpenEducation team. We will give an API key that will be associated with a wallet that contains funding that you can use to reward students.

# 2. Collect the students' IDs and addresses

Before you can reward students, the OpenEducation team requires the students' wallet addresses. As such, you can collect them through a Moodle quiz/assignment. We need you to provide us with a CSV in the following format.

```
username, smileycoin_wallet_address
```

The `username` can either be the Moodle one, or the GitHub one. You will use it when you will want to reward said student. You could also provide us with two CSV files, one with the Moodel id, and one with the GitHub one. This will allow you to use either username when submitting rewards.

# 3. Get & set up the Smileycoin CLI

The Smileycoin CLI is available at [github.com/Jokeswar/smileycoin-api/bin/smly-cli](https://github.com/Jokeswar/smileycoin-api/blob/master/bin/smly-cli.sh). You can quickly download it by running:

```
wget https://raw.githubusercontent.com/Jokeswar/smileycoin-api/master/bin/smly-cli.sh
```

Before running any commands using CLI, you must set up a few environment variables:

- `SMILEYCOIN_API_KEY` - this is the API key received in step 1
- `SMILEYCOIN_ENDPOINT` - this is the address of the Smileycoin API (e.g: http://localhost:8000). The official UPB API is found at http://141.85.224.55.

**Note**: You will find more information on how to run the script by executing `smly-cli.sh --help`.

# 4. Reward students

To distribute rewards to a student you can run:

```
smly-cli.sh submit <username> <amount>
```

Where `<username>` is the id of the student received in step 1 (it can either be the Moodle or the GitHub one). The `<amount>` argument refers to the number of Smileycoins you want to give out.

Example:

```
smly-cli.sh submit gigel.gigescu 10.5
```

**Note**: Each time a student is rewarded, a fee of **0.001** SmileyCoins will have to be paid out. This means that you need **1.001** funds in order to reward a student with 1 coin.

# 5. Check funds

To check the available funds run:

```
smly-cli.sh info
```
This will return a response similar to:

```
{
    "funds": 54.3, // the funds available
    "address": 3KZ98MnX4Uzv7hcQNyA5QfMaGCqLvbF3Sp // the wallet address
}
```
