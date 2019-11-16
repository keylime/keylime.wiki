Place holder page for all VTPM architecture / design and engineering tasks.

## Agent Changes

## Verifier changes

A new key called "need_prov_quote" is made in the agent dictionary

Invoke_get_prov_quote 

Current work in progress patch is [available here](https://github.com/keylime/keylime/pull/197) - this is to enable verifiers to talk to one another.

## Merkle Tree Quote pooling

We are currently using this Merkle Tree library: https://github.com/vpaliy/merklelib

This library may need to be installed before running Keylime (include in installer.sh?). The library includes functions to initialize a Merkle tree, finding the root of the Merkle tree, and finding a proof (hash pathway) to get from a target leaf that contains a hashed nonce up to the root node. In order to verify that a nonce is in the Merkle tree, we must get a proof using the Merkle tree structure and the nonce. The proof is then used to verify whether or not the nonce is in the Merkle tree. 

Our plan is to initialize a Merkle tree in the provider verifier, and collect nonces for every GET request from a tenant verifier. When the TPM is ready to use, we then send the Merkle tree root in the GET request to the provider agent/hardware TPM and receive a quote. The quote will then be sent along with the tree back to the tenant verifier. The tenant will need the tree to find if the sent nonce is located within the tree.

## Network Architecture

## Registration Process

## Deployment Methods

