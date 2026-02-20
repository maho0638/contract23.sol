# contract23.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

// Solidity Web3 message contract
contract Contract23 {
    string public message = "Building on Base network";

    function updateMessage(string memory _msg) public {
        message = _msg;
    }
}
