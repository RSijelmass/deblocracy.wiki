Getter methods- similar to attribute accessor - all getters use constant return 
For Setter method - need an event to test return value
Vote is the big setter method - want to set
sender.votedFor = candidateID 
Test if an event has been logged 
Result returns a transaction object : loggedEvent = result.logs[0].event;
Inherited contract 


Constant returns 
Getter methods- similar to attribute accessor - all getters use constant return 
No transaction 
No gas/ether used


Sender is the account that is tested

https://github.com/ConsenSys/smart-contract-best-practices


https://github.com/AdrianClv/ethereum-voting/blob/master/protocol.sol

https://github.com/domschiener/publicvotes/blob/master/contracts/contract.sol

Why do parameters have an _ ?