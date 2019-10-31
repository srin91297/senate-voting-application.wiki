# Security Requirements
 * A Voter user should not be able to see vote results
 * An Admin user should only be able to calculate votes, look at vote calculation results, and create/delete/edit candidates
 * When a vote recount is issued results should be presented to the user admin
 * A voter's individual vote should not be seen by anyone or be edited by anyone once submitted
 * The system should validate all user input on the client side
 * The system should validate all forms it presents to users on the server side
 * The database which stores all user account information must encrypt user information before it is stored
 * The database which stores all voter information must encrypt votes before it is stored
 * The system messages it sends and receives will be encrypted using a textbook SSL
 * The system will hand out a security token to authenticate users upon login
 * The system will log all activity