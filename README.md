# Lottery-with-Random-Winner
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/access/Ownable.sol";

contract BaseLottery is Ownable {
    address[] public participants;
    address public winner;
    uint256 public ticketPrice = 0.01 ether;
    bool public lotteryOpen = true;

    event TicketBought(address player);
    event WinnerPicked(address winner);

    function buyTicket() external payable {
        require(lotteryOpen, "Lottery closed");
        require(msg.value == ticketPrice, "Wrong price");
        participants.push(msg.sender);
        emit TicketBought(msg.sender);
    }

    function pickWinner() external onlyOwner {
        require(participants.length > 0, "No players");
        uint256 index = uint256(keccak256(abi.encodePacked(block.timestamp, block.prevrandao))) % participants.length;
        winner = participants[index];
        lotteryOpen = false;
        payable(winner).transfer(address(this).balance);
        emit WinnerPicked(winner);
    }

    function resetLottery() external onlyOwner {
        delete participants;
        winner = address(0);
        lotteryOpen = true;
    }
}
