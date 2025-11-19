<template>
  <h1>My First Web3 dApp</h1>

  <button @click="connectWallet">Connect Wallet</button>

  <p v-if="account">Connected: {{ account }}</p>
  <p v-if="balance">Balance: {{ balance }} ETH</p>
  <p v-if="network">Network: {{ network }}</p>

  <div v-if="account" style="margin-top: 30px;">
    <h3>Send ETH</h3>
    <input v-model="recipient" placeholder="Recipient address (0x...)" />
    <input v-model="amount" placeholder="Amount in ETH" type="text" step="0.0001" />
    <button @click="sendEth">Send</button>

    <p v-if="txHash">
      ✅ Transaction sent!  
      <a :href="`https://sepolia.etherscan.io/tx/${txHash}`" target="_blank" style="color: #4caf50;">
        View on Etherscan
      </a>
    </p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { ethers } from 'ethers'

// === Reactive Variables ===
const account = ref(null)
const balance = ref(null)
const network = ref(null)
const recipient = ref('')    // ← wajib ada
const amount = ref('')       // ← wajib ada
const txHash = ref(null)     // ← wajib ada

// === Connect Wallet ===
async function connectWallet() {
  if (window.ethereum) {
    try {
      const provider = new ethers.BrowserProvider(window.ethereum)
      const accounts = await provider.send("eth_requestAccounts", [])
      const signer = await provider.getSigner()
      account.value = accounts[0]

      const bal = await provider.getBalance(account.value)
      balance.value = ethers.formatEther(bal)

      const net = await provider.getNetwork()
      network.value = net.name
    } catch (error) {
      console.error("User rejected request or MetaMask error:", error)
    }
  } else {
    alert("MetaMask not detected! Please install MetaMask.")
  }
}

// === Send ETH ===
async function sendEth() {
  if (!recipient.value || !amount.value) {
    alert("Please fill recipient and amount.")
    return
  }

  try {
    const provider = new ethers.BrowserProvider(window.ethereum)
    const signer = await provider.getSigner()

    const tx = await signer.sendTransaction({
      to: recipient.value,
      value: ethers.parseEther(amount.value)
    })

    txHash.value = tx.hash
    console.log("Transaction sent:", tx)
    alert("Transaction sent successfully!")
  } catch (error) {
    console.error("Transaction failed:", error)
    alert("Transaction failed. Check console for details.")
  }
}
</script>

<style>
body {
  background: #111;
  color: #fff;
  font-family: Arial, sans-serif;
  text-align: center;
  margin-top: 50px;
}

button {
  background: #4CAF50;
  color: white;
  padding: 10px 18px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin: 5px;
}

button:hover {
  background: #45a049;
}

input {
  padding: 8px;
  margin: 5px;
  border-radius: 6px;
  border: 1px solid #ccc;
  width: 250px;
}

a {
  color: #4caf50;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}
</style>
