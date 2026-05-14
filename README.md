# pat2-subtask3

#include <iostream>

using namespace std;

int main()
{
    // Constant for total experiments
    const int TOTAL_EXPERIMENTS = 4;

    // Loop through all experiments
    for(int experiment = 1; experiment <= TOTAL_EXPERIMENTS; experiment++)
    {
        float reading;
        float total = 0;
        float average;

        cout << "\nExperiment " << experiment << endl;

        // Loop for 3 readings
        for(int i = 1; i <= 3; i++)
        {
            cout << "Enter reading " << i << ": ";
            cin >> reading;

            total += reading;
        }

        // Calculate average
        average = total / 3;

        // Display average
        cout << "Average: " << average << endl;

        // Check acceptable range
        if(average < 100)
        {
            cout << "Below acceptable range" << endl;
        }
        else if(average >= 100 && average <= 300)
        {
            cout << "Within acceptable range" << endl;
        }
        else
        {
            cout << "Above acceptable range" << endl;
        }
    }

    cout << "\nAll experiments completed." << endl;

    return 0;
}
