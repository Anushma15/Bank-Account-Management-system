#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

class Account {
    int accNo;
    char name[50];
    char type;
    float balance;

public:
    void createAccount() {
        cout << "\nEnter Account No: ";
        cin >> accNo;
        cout << "Enter Account Holder Name: ";
        cin.ignore();
        cin.getline(name, 50);
        cout << "Enter Account Type (S for Savings / C for Current): ";
        cin >> type;
        type = toupper(type);
        cout << "Enter Initial Deposit Amount: ";
        cin >> balance;
        cout << "\nAccount Created Successfully!\n";
    }

    void showAccount() const {
        cout << "\nAccount No: " << accNo;
        cout << "\nAccount Holder Name: " << name;
        cout << "\nAccount Type: " << type;
        cout << "\nBalance: " << balance << endl;
    }

    void modifyAccount() {
        cout << "\nModify Account Holder Name: ";
        cin.ignore();
        cin.getline(name, 50);
        cout << "Modify Account Type: ";
        cin >> type;
        type = toupper(type);
        cout << "Modify Balance Amount: ";
        cin >> balance;
    }

    void deposit(float amt) { balance += amt; }
    void withdraw(float amt) { balance -= amt; }

    void report() const {
        cout << setw(10) << accNo << setw(20) << name << setw(10) << type << setw(10) << balance << endl;
    }

    int getAccNo() const { return accNo; }
    float getBalance() const { return balance; }
    char getType() const { return type; }
};

void writeAccount() {
    Account ac;
    ofstream outFile("bank.dat", ios::binary | ios::app);
    ac.createAccount();
    outFile.write(reinterpret_cast<char*>(&ac), sizeof(Account));
    outFile.close();
}

void displayAccount(int n) {
    Account ac;
    ifstream inFile("bank.dat", ios::binary);
    bool found = false;
    while (inFile.read(reinterpret_cast<char*>(&ac), sizeof(Account))) {
        if (ac.getAccNo() == n) {
            ac.showAccount();
            found = true;
        }
    }
    inFile.close();
    if (!found) cout << "\nAccount Not Found!";
}

void modifyAccount(int n) {
    Account ac;
    fstream file("bank.dat", ios::binary | ios::in | ios::out);
    bool found = false;
    while (!file.eof() && file.read(reinterpret_cast<char*>(&ac), sizeof(Account))) {
        if (ac.getAccNo() == n) {
            ac.showAccount();
            cout << "\nEnter New Details for Account: ";
            ac.modifyAccount();
            int pos = (-1) * static_cast<int>(sizeof(Account));
            file.seekp(pos, ios::cur);
            file.write(reinterpret_cast<char*>(&ac), sizeof(Account));
            cout << "\nAccount Updated Successfully!";
            found = true;
        }
    }
    file.close();
    if (!found) cout << "\nAccount Not Found!";
}

void deleteAccount(int n) {
    Account ac;
    ifstream inFile("bank.dat", ios::binary);
    ofstream outFile("temp.dat", ios::binary);
    while (inFile.read(reinterpret_cast<char*>(&ac), sizeof(Account))) {
        if (ac.getAccNo() != n)
            outFile.write(reinterpret_cast<char*>(&ac), sizeof(Account));
    }
    inFile.close();
    outFile.close();
    remove("bank.dat");
    rename("temp.dat", "bank.dat");
    cout << "\nAccount Deleted Successfully!";
}

void displayAll() {
    Account ac;
    ifstream inFile("bank.dat", ios::binary);
    cout << "\n\n==== Account Holder List ====\n";
    cout << setw(10) << "Acc No" << setw(20) << "Name" << setw(10) << "Type" << setw(10) << "Balance\n";
    while (inFile.read(reinterpret_cast<char*>(&ac), sizeof(Account))) {
        ac.report();
    }
    inFile.close();
}

void depositWithdraw(int n, int option) {
    Account ac;
    fstream file("bank.dat", ios::binary | ios::in | ios::out);
    bool found = false;
    while (!file.eof() && file.read(reinterpret_cast<char*>(&ac), sizeof(Account))) {
        if (ac.getAccNo() == n) {
            ac.showAccount();
            float amt;
            if (option == 1) {
                cout << "\nEnter Amount to Deposit: ";
                cin >> amt;
                ac.deposit(amt);
            } else if (option == 2) {
                cout << "\nEnter Amount to Withdraw: ";
                cin >> amt;
                if (amt <= ac.getBalance())
                    ac.withdraw(amt);
                else
                    cout << "\nInsufficient Balance!";
            }
            int pos = (-1) * static_cast<int>(sizeof(Account));
            file.seekp(pos, ios::cur);
            file.write(reinterpret_cast<char*>(&ac), sizeof(Account));
            cout << "\nTransaction Completed Successfully!";
            found = true;
        }
    }
    file.close();
    if (!found) cout << "\nAccount Not Found!";
}

int main() {
    int choice, num;
    do {
        cout << "\n\n=== BANK ACCOUNT MANAGEMENT SYSTEM ===";
        cout << "\n1. Create New Account";
        cout << "\n2. Deposit Amount";
        cout << "\n3. Withdraw Amount";
        cout << "\n4. Balance Enquiry";
        cout << "\n5. All Account Holder List";
        cout << "\n6. Close an Account";
        cout << "\n7. Modify an Account";
        cout << "\n8. Exit";
        cout << "\n\nEnter Your Choice (1-8): ";
        cin >> choice;

        switch (choice) {
        case 1: writeAccount(); break;
        case 2:
            cout << "\nEnter Account No: ";
            cin >> num;
            depositWithdraw(num, 1);
            break;
        case 3:
            cout << "\nEnter Account No: ";
            cin >> num;
            depositWithdraw(num, 2);
            break;
        case 4:
            cout << "\nEnter Account No: ";
            cin >> num;
            displayAccount(num);
            break;
        case 5: displayAll(); break;
        case 6:
            cout << "\nEnter Account No: ";
            cin >> num;
            deleteAccount(num);
            break;
        case 7:
            cout << "\nEnter Account No: ";
            cin >> num;
            modifyAccount(num);
            break;
        case 8:
            cout << "\nExiting Program. Thank You!\n";
            break;
        default: cout << "\nInvalid Option!";
        }
    } while (choice != 8);

    return 0;
}
