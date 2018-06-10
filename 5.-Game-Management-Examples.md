## Leaderboard Usage Example

    #include <iostream>
    #include <GNGL/game_management.h> // Include the header for the module!
    using namespace std;

    void main()
    {
        gn::Leaderboard* leaderboard = gn::createLeaderboard(3); // Creates a top 3 leaderboard.
        
        gn::scoreReg score1 = gn::createScore("Charles", 100); // Creates a score register.
        gn::scoreReg score2 = gn::createScore("Peter", 200);
        gn::scoreReg score3 = gn::createScore("James", 50);

        leaderboard->addScore(score1); // Adds the score register to the leaderboard.
        leaderboard->addScore(score2);
        leaderboard->addScore(score3);

        cout << "Scores:" << endl; // Shows the information of the score regiters that were created.
        cout << score1.name << " - " << score1.score << endl;
        cout << score2.name << " - " << score2.score << endl;
        cout << score3.name << " - " << score3.score << endl;

        gn::scoreReg topScore = leaderboard->getTopScore(); // Gets the score register saved at the top, and saves it in a 
                                                            // local score register.

        cout << "\nTop Score:" << endl;
        cout << topScore.name << " - " << topScore.score << endl; // Shows the information from the top player.

        cout << "\nClearing Leaderboard..." << endl;
        leaderboard->clearLeaderboard(); // Clears the leaderboard's contents.

        gn::scoreReg score4 = gn::createScore("John", 50); // Creates a new score register.
        gn::scoreReg score5 = gn::createScore("Mary", 400);
        gn::scoreReg score6 = gn::createScore("Rachel", 75);

        leaderboard->addScore(score4); // Adds the register to the now empty leaderboard.
        leaderboard->addScore(score5);
        leaderboard->addScore(score6);

        int bestScore = leaderboard->getBestScore(); // Gets only the score value from the register.
        cout << "\nBest Score: " << bestScore << endl;

        string bestPlayer = leaderboard->getBestPlayer(); // Gets only the name of the best player.
        cout << "\nBest Player: " << bestPlayer << endl;

        gn::scoreReg score;

        cout << "\nScores: " << endl;
        for (int i = 1; i <= leaderboard->getCurrentSize(); i++) // Uses the size of the leaderboard to go through all of 
                                                                 // the scores stored inside it.
        {
            score = leaderboard->retrieveScore(i);
            cout << score.name << " - " << score.score << endl;
        }

        leaderboard->resizeLeaderboard(1); // Changes the size of the leaderboard to make it hold a single high score.

        cout << "\nScores: " << endl;
        for (int i = 1; i <= leaderboard->getCurrentSize(); i++) // Only one score remained in the ranking;
        {
            score = leaderboard->retrieveScore(i);
            cout << score.name << " - " << score.score << endl;
        }

        gn::destroyLeaderboard(leaderboard); // Destroy the leaderboard when you are done!

        cin.get();
    }
