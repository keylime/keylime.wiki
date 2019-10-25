## Deep Quote

A "deep quote" is an operation creating a link between a hardware TPM and a TPM within a virtual machine (vTPM), thus creating a cryptographic relationship between them. This allows Keylime to utilize a hardware root of trust even when running inside a VM. The whole "deep quote" operation consists of a quote from the host's physical TPM (signed by its AIK) and a quote from the vTPM. In Xen, the quotes are packaged together (as two separate quotes) with the nonce going through both of them. 

Since many VMs can be running on a single physical machine, the whole operation has to be designed so that requests from vTPMs do not overwhelm the hardware TPM. In a basic implementation, where every vTPM sends a request to the TPM separately, the TPM would not be able to efficiently handle all the incoming requests. A more efficient way of implementing would be to request the hardware TPM's quote in batches. With this approach, the flow would look something like this:
- vTPM sends a request for hardware TPM quote to the provider's agent
- the provider's agent gathers requests from multiple vTPMs while it's waiting for the previous quote to be processed by the hardware TPM
- the provider's agent hashes together (using a Merkle tree) all the requests and sends the final hash to the hardware TPM
- the hardware TPM signs the hash and sends it to the provider's agent
- the provider's agent distributes the quote to all vTPMs that requested it

This way the number of quotes the hardware TPM needs to do is dramatically reduced (e.g. if batch size is 5, the number of quotes would be n/5 where n is the number of requests).

## Important links

- [discussion about the deep quote operation in the swtpm project](https://github.com/stefanberger/swtpm/issues/145)
- [QEMU support for TPM](https://github.com/qemu/qemu/blob/master/docs/specs/tpm.txt)
- [libvirt support for TPM](https://libvirt.org/formatdomain.html#elementsTpm)