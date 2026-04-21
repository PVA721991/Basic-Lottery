# Basic-Lottery
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract BasicLottery {
    address[] public players;
    uint256 public ticketPrice = 0.01 ether;

    function enter() public payable {
        require(msg.value == ticketPrice, "Incorrect ticket price");
        players.push(msg.sender);
    }

    function pickWinner() public {
        require(players.length > 0, "No players");
        uint256 index = uint256(keccak256(abi.encodePacked(block.timestamp, block.prevrandao))) % players.length;
        payable(players[index]).transfer(address(this).balance);
        delete players; // reset
    }

    function getPlayersCount() public view returns (uint256) {
        return players.length;
    }
}
