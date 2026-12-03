# Frequently Asked Questions (FAQ)

Answers to common questions about integrating, customizing, and building Stellar dApps with **StellarKit UI**.

---

## 1. How do I use StellarKit UI with Next.js App Router?

Wrap your root or route-group layout (`app/layout.tsx`) with the `StellarKitProvider` inside a Client Component wrapper so Server Components can render seamlessly underneath:

```tsx
// app/providers.tsx
'use client';

import type { ReactNode } from 'react';
import { StellarKitProvider } from '@stellarkit/ui';

export function Providers({ children }: { children: ReactNode }) {
  return (
    <StellarKitProvider network="testnet" autoConnect>
      {children}
    </StellarKitProvider>
  );
}
```

Then include `<Providers>` in `app/layout.tsx`:

```tsx
// app/layout.tsx
import { Providers } from './providers';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

---

## 2. How do I connect a specific wallet (Freighter, Albedo)?

Use the `useWallet` hook to trigger a connection directly to a named wallet adapter without opening the full wallet selector modal:

```tsx
'use client';

import { useWallet } from '@stellarkit/ui';

export function DirectConnectButtons() {
  const { connect, disconnect, address, isConnected, walletName } = useWallet();

  if (isConnected) {
    return (
      <div>
        <p>Connected via {walletName}: {address}</p>
        <button onClick={disconnect}>Disconnect</button>
      </div>
    );
  }

  return (
    <div className="flex gap-2">
      <button onClick={() => connect('freighter')}>Connect Freighter</button>
      <button onClick={() => connect('albedo')}>Connect Albedo</button>
    </div>
  );
}
```

---

## 3. How do I switch between testnet and mainnet?

Pass the initial `network` prop to `StellarKitProvider`, or switch dynamically at runtime using `setNetwork` from `useWallet`:

```tsx
'use client';

import { useWallet } from '@stellarkit/ui';

export function NetworkSwitcher() {
  const { network, setNetwork } = useWallet();

  return (
    <button
      onClick={() => setNetwork(network === 'testnet' ? 'mainnet' : 'testnet')}
    >
      Current Network: {network} (Click to switch)
    </button>
  );
}
```

---

## 4. How do I customize the component styles?

StellarKit UI components accept standard `className` overrides and read CSS custom properties so you can theme colors, radii, and typography with Tailwind CSS:

```tsx
import { WalletButton } from '@stellarkit/ui';

export function BrandedWalletButton() {
  return (
    <WalletButton
      className="rounded-full bg-indigo-600 px-5 py-2.5 text-white hover:bg-indigo-500"
    />
  );
}
```

You can also override theme tokens globally in `app/globals.css`:

```css
:root {
  --stellarkit-primary: #4f46e5;
  --stellarkit-radius: 0.75rem;
}
```

---

## 5. How do I handle transaction errors?

Wrap signing and submission calls in a `try / catch` block and inspect structured Stellar / Horizon error codes (such as user rejection, insufficient XLM reserve, or `tx_bad_seq`):

```tsx
'use client';

import { useState } from 'react';
import { useWallet } from '@stellarkit/ui';

export function SendPaymentButton({ xdr }: { xdr: string }) {
  const { signAndSubmit } = useWallet();
  const [error, setError] = useState<string | null>(null);

  const handleSubmit = async () => {
    setError(null);
    try {
      const result = await signAndSubmit(xdr);
      console.log('Transaction hash:', result.hash);
    } catch (err) {
      const message = err instanceof Error ? err.message : 'Transaction failed';
      if (message.includes('User declined')) {
        setError('Signature request was cancelled in your wallet.');
      } else if (message.includes('op_underfunded')) {
        setError('Insufficient balance to cover the transfer and base reserve.');
      } else {
        setError(message);
      }
    }
  };

  return (
    <div>
      <button onClick={handleSubmit}>Submit Transaction</button>
      {error && <p role="alert" className="text-sm text-red-500">{error}</p>}
    </div>
  );
}
```

---

## 6. Does StellarKit UI support React 19 and Next.js 16?

Yes. All hooks and client components are compatible with React 19 and Next.js 15/16 App Router. Make sure any component calling `useWallet` or rendering interactive modals includes the `'use client'` directive at the top of the file.

---

## 7. How do I format Stellar public keys safely in the UI?

Use a deterministic truncation helper when displaying `G...` public keys or `C...` Soroban contract IDs while keeping the full address accessible via `title` or `aria-label`:

```tsx
export function formatAddress(address: string, visibleChars = 4): string {
  if (address.length <= visibleChars * 2) return address;
  return `${address.slice(0, visibleChars)}...${address.slice(-visibleChars)}`;
}
```

---

## 8. How do I configure a custom Horizon or Soroban RPC URL?

Pass `horizonUrl` and `sorobanRpcUrl` options into `StellarKitProvider` when targeting a private node, Futurenet, or dedicated RPC provider:

```tsx
<StellarKitProvider
  network="mainnet"
  horizonUrl="https://stellar.org"
  sorobanRpcUrl="https://sorobanrpc.com"
>
  {children}
</StellarKitProvider>
```

---

## 9. How do I check if a wallet extension is installed before connecting?

Inspect the `availableWallets` array returned by `useWallet()` to display an install prompt when a browser extension such as Freighter is not detected:

```tsx
const { availableWallets } = useWallet();
const freighterInstalled = availableWallets.some(
  (w) => w.id === 'freighter' && w.isInstalled
);
```

---

## 10. How do I persist wallet connections across page reloads?

Enable `autoConnect` on `StellarKitProvider`. When enabled, StellarKit UI remembers the last connected adapter in browser storage and silently restores the session on subsequent visits without prompting the user again unless permissions were revoked.

---

## 11. Can I use StellarKit UI with Soroban smart contract invocations?

Yes. Build your Soroban transaction XDR with `@stellar/stellar-sdk`, then pass the unsigned XDR string to `signTransaction(xdr)` from `useWallet()` before submitting it to your Soroban RPC endpoint.

---

## 12. Where can I report bugs or request new components?

Open an issue in the [StellarKit UI GitHub repository](https://github.com) with your Next.js version, wallet adapter name, and minimal reproduction steps.
