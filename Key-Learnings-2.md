
Hashes instead of integer 
Instead of strings 


* Situations when we call- when we want to check something but not write something - read
* Transaction is writing 
* Test & live blockchain 


Write own index.html 
Write own index.js

Write a basic contract 

Hard coding names: write code for valid candidate 
Front end 


To initialise a contract with parameters, add parameters to 2_deploy_contracts file 
E.g:
module.exports = function(deployer) {
  deployer.deploy(Voting, ['Alice','Bob','Carlos']);
};

Don’t need to do the initialise values in the test 