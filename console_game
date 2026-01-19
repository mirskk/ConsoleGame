#include <iostream>
#include <cstdlib>
#include <ctime>
#include <cstring>
using namespace std;
const int HP_CAP = 20;

//compilation: g++ -std=c++11 -O2 campus_escape.cpp -o campus_escape.exe
// !!! Windows used for project creation
//linux/macOS alternative of system("cls") - system("clear")

void winScreen() {
    char y[6][5]; // Y
    char o[6][5]; // O
    char u[6][5]; // U
    char w[6][7]; // W
    char iv[6][5];// I
    char n[6][5]; // N
    for (int i =0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            y[i][j] = ' ';
            o[i][j] = ' ';
            u[i][j] = ' ';
            iv[i][j] = ' ';
            n[i][j] = ' ';
        }
    }
    for (int i =0; i < 6; i++) {
        for (int j = 0; j < 7; j++) {
            w[i][j] = ' ';
        }
    }
    //Y
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if (i == 0 && (j == 0 || j == 4)) {
                y[i][j] = 'o';
            } else if ((i == 1 || i == 2) && (j == 1 || j == 3)) {
                y[i][j] = 'o';
            } else if (i > 2 && j == 2) {
                y[i][j] = 'o';
            }
        }
    }
    //O
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if ((i == 0 || i == 5) && (j != 0 && j != 4)) {
                o[i][j] = 'o';
            } else if ((j == 0 || j == 4) && (i != 0 && i != 5)) {
                o[i][j] = 'o';
            }
        }
    }
    //U
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if (i != 5 && (j == 0 || j == 4)) {
                u[i][j] = 'o';
            } else if (i == 5 && (j != 0 && j != 4)) {
                u[i][j] = 'o';
            }
        }
    }
    //W
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 7; j++) {
            if (i != 5 && (j == 0 || j == 6)) {
                w[i][j] = 'o';
            } else if (i == 5 && (j == 1 || j == 5)) {
                w[i][j] = 'o';
            } else if ((i != 0 && i != 5) && (j == 2 || j == 4)) {
                w[i][j] = 'o';
            } else if (i == 0 && j == 3) {
                w[i][j] = 'o';
            }
        }
    }
    //I
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if (j == 2) {
                iv[i][j] = 'o';
            } else if ((i == 0 || i == 5) && (j == 1 || j == 3)) {
                iv[i][j] = 'o';
            }
        }
    }
    //N
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if (j == 0 || j == 4) {
                n[i][j] = 'o';
            } else if ((i == 1 || i == 2 || i == 3) && (i == j)) {
                n[i][j] = 'o';
            }
        }
    }
    
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            cout << y[i][j] << ' ';
        } cout << "   ";
        for (int j = 0; j < 5; j++) {
            cout << o[i][j] << ' ';
        } cout << "   ";
        for (int j = 0; j < 5; j++) {
            cout << u[i][j] << ' ';
        }
        cout << endl;
    }
    cout<<endl;
    
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 7; j++) {
            cout<<w[i][j]<<' ';
        } cout << "   ";
        for (int j = 0; j < 5; j++) {
            cout<<iv[i][j]<<' ';
        } cout << "   ";
        for (int j = 0; j < 5; j++) {
            cout<<n[i][j]<<' ';
        }
        cout<<endl;
    }
}

void endScreen() {
    char y[6][5]; // Y
    char o[6][5]; // O
    char u[6][5]; // U
    char d[6][5]; // D
    char iv[6][5];// I
    char e[6][5]; // E
    for (int i =0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            y[i][j] = ' ';
            o[i][j] = ' ';
            u[i][j] = ' ';
            d[i][j] = ' ';
            iv[i][j] = ' ';
            e[i][j] = ' ';
        }
    }
    //Y
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if (i == 0 && (j == 0 || j == 4)) {
                y[i][j] = 'o';
            } else if ((i == 1 || i == 2) && (j == 1 || j == 3)) {
                y[i][j] = 'o';
            } else if (i > 2 && j == 2) {
                y[i][j] = 'o';
            }
        }
    }
    //O
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if ((i == 0 || i == 5) && (j != 0 && j != 4)) {
                o[i][j] = 'o';
            } else if ((j == 0 || j == 4) && (i != 0 && i != 5)) {
                o[i][j] = 'o';
            }
        }
    }
    //U
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if (i != 5 && (j == 0 || j == 4)) {
                u[i][j] = 'o';
            } else if (i == 5 && (j != 0 && j != 4)) {
                u[i][j] = 'o';
            }
        }
    }
    //D
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if (j == 0) {
                d[i][j] = 'o';
            } else if ((i == 0 || i == 5) && j < 3) {
                d[i][j] = 'o';
            } else if ((i == 1 || i == 4) && j == 3) {
                d[i][j] = 'o';
            } else if ((i == 2 || i == 3) && j == 4) {
                d[i][j] = 'o';
            }
        }
    }
    //I
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if (j == 2) {
                iv[i][j] = 'o';
            } else if ((i == 0 || i == 5) && (j == 1 || j == 3)) {
                iv[i][j] = 'o';
            }
        }
    }
    //E
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            if (i == 0 || i == 5 || j == 0 || i == 2 && j != 4) {
                e[i][j] = 'o';
            }
        }
    }
    //D again
    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            cout << y[i][j] << ' ';
        } cout << "   ";
        for (int j = 0; j < 5; j++) {
            cout << o[i][j] << ' ';
        } cout << "   ";
        for (int j = 0; j < 5; j++) {
            cout << u[i][j] << ' ';
        }
        cout << endl;
    }
    cout<<endl;

    for (int i = 0; i < 6; i++) {
        for (int j = 0; j < 5; j++) {
            cout<<d[i][j]<<' ';
        } cout << "   ";
        for (int j = 0; j < 5; j++) {
            cout<<iv[i][j]<<' ';
        } cout << "   ";
        for (int j = 0; j < 5; j++) {
            cout<<e[i][j]<<' ';
        } cout << "   ";
        for (int j = 0; j < 5; j++) {
            cout<<d[i][j]<<' ';
        }
        cout<<endl;
    }
}

enum InputType {
    CIN_MOVE,
    CIN_USE_ITEM,
    CIN_QUIT,
    CIN_INVALID
};

InputType classifyInput(char ch) {
    if (ch == 'W' || ch == 'w' || ch == 'A' || ch == 'a' || ch == 'S' || ch == 's' || ch == 'D' || ch == 'd')
        return CIN_MOVE;

    if (ch == 'U' || ch == 'u')
        return CIN_USE_ITEM;

    if (ch == 'Q' || ch == 'q')
        return CIN_QUIT;

    return CIN_INVALID;
}

bool inBounds(int r, int c, int h, int w) {
    if (c < w && r < h && r >= 0 && c >= 0) {
        return true;
    }
    return false;
}

bool isWalkable(char ch) {
    if (ch == '.') {
        return true;
    }
    return false;
}

bool hasKey(const char* inventory, int invSize) {
    for (int i = 0; i < invSize; i++) {
        if (inventory[i] == 'K') return true;
    }
    return false;
}

char** createMap(int h, int w) {
    
    int midRow = h / 2;
    int midCol = w / 2;
    //TOP OF H wall indices
    int topSegmentStart = 1; // start from row 1
    int topSegmentEnd = h/2 - 1; // end at mid wall, exclude x-axis wall
    int midOfTopSegment = (topSegmentStart + topSegmentEnd) / 2; // location of mid segment
    int uBlockRadius = 3 / 2; // half the size of the hole (1)
    int uStartRow = midOfTopSegment - uBlockRadius; // beginning excluding the holes
    int uEndRow = midOfTopSegment + uBlockRadius; // end excluding the holes
    
    //BOTTOM OF H wall indices
    int bottomSegmentStart = 11; // start from row 11
    int bottomSegmentEnd = h/2 + 7; // end at bottom wall
    int midOfBottomSegment = (bottomSegmentStart + bottomSegmentEnd) / 2; //even mid bottom segment
    int bBlockRadius = 2/2; // half the size of the hole (1)
    int bStartRow = midOfBottomSegment - bBlockRadius + 1; // creating even hole 2 dots
    int bEndRow = midOfBottomSegment + bBlockRadius; // end of hole
    
    //LEFT OF W wall indices
    int leftSegmentStart = 1; // start from col 1
    int leftSegmentEnd = w/2 - 1; // end at mid col, exclude y-axis wall
    int midLeftSegment = (leftSegmentStart + leftSegmentEnd) / 2;
    int lBlockRadius = 4/2;
    int lStartCol = midLeftSegment - lBlockRadius + 1;
    int lEndCol = midLeftSegment + lBlockRadius;
    
    //RIGHT OF W wall indices
    int rightSegmentStart = 19; // start from col 19
    int rightSegmentEnd = w/2 + 15; // end at right wall
    int midRightSegment = (rightSegmentStart + rightSegmentEnd) / 2;
    int rBlockRadius = 4/2;
    int rStartCol = midRightSegment - rBlockRadius + 1;
    int rEndCol = midRightSegment + rBlockRadius;
    
    char** map = new char*[h];
    for (int i = 0; i < h; i++) {
        map[i] = new char[w];
        for (int j = 0; j < w; j++) {
            if ((i == 0 || i == h - 1 || j == 0 || j == w - 1) || (i == h/2 || j == w/2)) {
                map[i][j] = '#';
            } else {
                map[i][j] = '.';
            }
            //entrance on Y-axis top from W mid part
            if (j == midCol && i >= uStartRow && i <= uEndRow) {
                map[i][j] = '.';
            }
            //entrance on Y-axis bottom from W mid part
            if (j == midCol && i >= bStartRow && i <= bEndRow) {
                map[i][j] = '.';
            }
            //entrance on X-axis left from H mid part
            if (i == midRow && j >= lStartCol && j <= lEndCol) {
                map[i][j] = '.';
            }
            //entrance on X-axis right from H mid part
            if (i == midRow && j >= rStartCol && j <= rEndCol) {
                map[i][j] = '.';
            }
        }
    }
    return map;
}

void placeRandomRoom(char** map, int rowStart, int rowEnd, int colStart, int colEnd, char ch) {
    int r, c;
    do {
        r = rand() % (rowEnd - rowStart + 1) + rowStart;
        c = rand() % (colEnd - colStart + 1) + colStart;
    } while (map[r][c] != '.');
    map[r][c] = ch;
}

void fillRooms(char** map, int h, int w) {
    //H=20, W=35
    //first room, top left
    int r1StartR = 1;
    int r1EndR = 9;
    int r1StartC = 1;
    int r1EndC = 16;
    //second room, top right
    int r2StartR = r1StartR;
    int r2EndR = r1EndR;
    int r2StartC = 18;
    int r2EndC = 33;
    //third room, bottom left
    int r3StartR = 11;
    int r3EndR = 18;
    int r3StartC = r1StartC;
    int r3EndC = r1EndC;
    //fourth room, bottom right
    int r4StartR = r3StartR;
    int r4EndR = r3EndR;
    int r4StartC = r2StartC;
    int r4EndC = r2EndC;

    char** room1;
    char** room2;
    char** room3;
    char** room4;

    placeRandomRoom(map, r1StartR, r1EndR, r1StartC, r1EndC, 'S');
    placeRandomRoom(map, r2StartR, r2EndR, r2StartC, r2EndC, 'S');
    placeRandomRoom(map, r3StartR, r3EndR, r3StartC, r3EndC, 'S');
    placeRandomRoom(map, r4StartR, r4EndR, r4StartC, r4EndC, 'S');

    placeRandomRoom(map, r1StartR, r1EndR, r1StartC, r1EndC, 'C');
    placeRandomRoom(map, r2StartR, r2EndR, r2StartC, r2EndC, 'C');
    placeRandomRoom(map, r3StartR, r3EndR, r3StartC, r3EndC, 'C');
    placeRandomRoom(map, r4StartR, r4EndR, r4StartC, r4EndC, 'C');
}

void destroyMap(char** m, int h) {
    for (int i = 0; i < h; i++) {
        delete[] m[i];
    }
    delete[] m;
}

void render(char** map, int h, int w,
            int pr, int pc, int php, int patk, int buffHits, int moves,
            const char* inv, int invSize, int enemiesAlive) {
    system("cls"); 
    const int HP_CAP = 20;

    for(int i=0; i<h; i++) {
        for(int j=0; j<w; j++)
            cout<<map[i][j];
        cout<<endl;
    }
    
    cout<<"HP: "<<php<<"/"<<HP_CAP
              << " | ATK: " << patk
              << " | BuffHits: " << buffHits
              << " | Moves: " << moves
              << " | EnemiesAlive: " << enemiesAlive
              << " | Items: ";
              
    for(int i = 0; i < invSize; i++)
        cout<<inv[i]<<" ";
    cout<<endl;
    
}

void randomEmptyCell(char** map, int h, int w, int* rr, int* cc) {
    int r, c;
    do {
        r = rand() % (h - 2) + 1;
        c = rand() % (w - 2) + 1;
    } while (map[r][c] != '.');
    *rr = r;
    *cc = c;
}

void placeRandom(char** map, int h, int w, char ch) {
    int r, c;
    randomEmptyCell(map, h, w, &r, &c);
    map[r][c] = ch;
}

char readInput() {
    char ch;
    cout<<"WASD to move, Q to quit, U+[1-6] to choose slot: "<<endl;
    cin>>ch;
    return ch;
}

void resolveCombat(int* php, int patk, int* buffHits, int* ehp, int eatk);
int enemyAt(int r, int c, int* enemiesR, int* enemiesC, bool* enemiesAlive, int n);
void tryPickupItem(char** map, int r, int c, char* inventory, int* invSize);

bool movePlayer(char** map, int h, int w, int* pr, int* pc, char dir,
                char* inventory, int* invSize, int* php, int patk, int* buffHits, 
                int* enemiesHP, int* enemiesATK, int* enemiesR, int* enemiesC, 
                bool* enemiesAlive, int enemyCount, bool* reachedExit) {
    int newr = *pr;
    int newc = *pc;
    switch(toupper(dir)) {
        case 'W': newr = *pr - 1; break;
        case 'A': newc = *pc - 1; break;
        case 'S': newr = *pr + 1; break;
        case 'D': newc = *pc + 1; break;
        default: return false;
    }
    if (!inBounds(newr, newc, h, w)) return false; 

    char object = map[newr][newc];

    if (object == '.') {
        map[*pr][*pc] = '.';
        map[newr][newc] = 'P';
        *pr = newr;
        *pc = newc;
        return true;
        
    } else if (object == 'E' || object == 'D') {
        for (int i = 0; i < enemyCount; i++) {
            if (!enemiesAlive[i]) continue;
            if (newr == enemiesR[i] && newc == enemiesC[i]) {
                resolveCombat(php, patk, buffHits, &enemiesHP[i], enemiesATK[i]);
                if (enemiesHP[i] <= 0) {
                    enemiesAlive[i] = false;
                    map[*pr][*pc] = '.';
                    map[newr][newc] = 'P';
                    *pr = newr;
                    *pc = newc;
                }
                break;
            }
        }
    } else if (object == 'X') {
        if (hasKey(inventory, *invSize)) {
            *reachedExit = true;
            map[*pr][*pc] = '.';
            map[newr][newc] = 'P';
            *pr = newr;
            *pc = newc;
            return true;
        }
        return false;
    } else if ((object == 'C' || object == 'S' || object == 'K') && *invSize < 6) {
        tryPickupItem(map, newr, newc, inventory, invSize);
        map[*pr][*pc] = '.';
        map[newr][newc] = 'P';
        *pr = newr;
        *pc = newc;
        return true;
    }
    return false;
}

void tryPickupItem(char** map, int r, int c, char* inventory, int* invSize) {
    if (*invSize < 6) {
        if (map[r][c] == 'C') {
            inventory[*invSize] = 'C';
            (*invSize)++;
            map[r][c] = '.';
        } else if (map[r][c] == 'S') {
            inventory[*invSize] = 'S';
            (*invSize)++;
            map[r][c] = '.';
        } else if (map[r][c] == 'K') {
            inventory[*invSize] = 'K';
            (*invSize)++;
            map[r][c] = '.';
        }
    }
}

void useItem(char* inventory, int* invSize, int slot, int* php, int* buffHits) {
    if (*invSize == 0) {
        cout<<"Inventory empty!";
        return;
    } if (slot >= *invSize) {
        cout<<"No item in that slot!";
        return;
    }
    char item = inventory[slot];
    if (item == 'K') {
        cout<<"Key cannot be consumed! Use at X.";
        return;
    }
    if (item == 'C') {
        *php += 5;
        if (*php > 20) *php = 20;
    } 
    if (item == 'S') {
        int remains = *buffHits % 3;
        if (remains != 0 ) {
            *buffHits += 3 - remains;
        } else {
            *buffHits += 3;
        }
    }

    for (int i = slot; i < *invSize - 1; i++)
        inventory[i] = inventory[i + 1];
    (*invSize)--;
}

void resolveCombat(int* php, int patk, int* buffHits, int* ehp, int eatk) {
    while (*php > 0 && *ehp > 0) {
        int pdmg = patk;
        if (*buffHits > 0) {
            pdmg += 2;
            (*buffHits)--;
        }
        *ehp -= pdmg;
        //remove logs before submit / or not?

        cout<<"Player hits: "<<"Enemy hp: "<<*ehp<<endl;

        if (*ehp <= 0) {
            cout<<"Enemy defeated"; 
            break;
        }

        *php -= eatk;
        cout<<"Enemy hits: "<<"Player hp: "<<*php<<endl;


        if (*php <= 0) {
            cout<<"You died"; 
            break;
        }
    }
}
int enemyAt(int r, int c, int* enemiesR, int* enemiesC, bool* enemiesAlive, int n) {
    for (int i = 0; i < n; i++) {
        if (enemiesAlive[i] && enemiesR[i] == r && enemiesC[i] == c)
            return i;
    }
    return -1;
}

void moveEnemies(char** map, int h, int w, int pr, int pc,
                 int* enemiesR, int* enemiesC, int* enemiesHP, int* enemiesATK,
                 bool* enemiesAlive, int enemyCount,
                 int* php, int patk, int* buffHits) {
    int dir[4][2] = {{-1,0},{0,-1},{1,0},{0,1}};

    for (int i = 0; i < enemyCount; i++) {
        if (!enemiesAlive[i]) continue;

        int r = enemiesR[i];
        int c = enemiesC[i];
        
        int dist = abs(r - pr) + abs(c - pc); //manhattan for E/D -> P chasing

        int newr = r, newc = c;

        if (dist <= 5) {
            if (r < pr && map[r+1][c] == '.' && enemyAt(r+1, c, enemiesR, enemiesC, enemiesAlive, enemyCount) == -1)
                newr = r + 1;
            else if (r > pr && map[r-1][c] == '.' && enemyAt(r-1, c, enemiesR, enemiesC, enemiesAlive, enemyCount) == -1)
                newr = r - 1;
            else if (c < pc && map[r][c+1] == '.' && enemyAt(r, c+1, enemiesR, enemiesC, enemiesAlive, enemyCount) == -1)
                newc = c + 1;
            else if (c > pc && map[r][c-1] == '.' && enemyAt(r, c-1, enemiesR, enemiesC, enemiesAlive, enemyCount) == -1)
                newc = c - 1;
        } else {
            for (int tries = 0; tries < 10; tries++) {
                int idx = rand() % 4;
                int nr = r + dir[idx][0];
                int nc = c + dir[idx][1];

                if (nr > 0 && nr < h-1 && nc > 0 && nc < w-1 &&
                    map[nr][nc] == '.' &&
                    enemyAt(nr, nc, enemiesR, enemiesC, enemiesAlive, enemyCount) == -1) {
                    newr = nr;
                    newc = nc;
                    break;
                }
            }
        }
        map[r][c] = '.';
        int oR = r, oC = c;
        
        int manhattan = abs(pr - newr) + abs(pc - newc); // manhattan for E/D -> P combat
        if (manhattan == 1) {
            resolveCombat(php, patk, buffHits, &enemiesHP[i], enemiesATK[i]);
            if (enemiesHP[i] <= 0) {
                enemiesAlive[i] = false;
                map[newr][newc] = '.';
                render(map, h, w, pr, pc, *php, patk, *buffHits, 0, nullptr, 0, *enemiesAlive);
                continue;
            } else {
                return;
            }
        }
        if (enemiesAlive[i]) {
            map[newr][newc] = (enemiesATK[i] == 3) ? 'E' : 'D';
        }
        enemiesR[i] = newr;
        enemiesC[i] = newc;
    }
}


int main() {
    bool playAgain = true;
    srand(time(0));
    
    while (playAgain) {
        char inventory[6] = {0};
        int invSize = 0;
        const int H = 20, W = 35, MAX_ENEMIES = 8;
        bool reachedExit = false, isQuitGame = false;
        int php = 14, patk = 3;
        int playerRow = -1, playerCol = -1, moves = 0;
        int BuffHits = 0;
    
        int MAX_INV = 6;
        int slot = 1;

        char** map = createMap(H, W);
        fillRooms(map, H, W);
    
        placeRandom(map, H, W, 'P');
        placeRandom(map, H, W, 'K');
        placeRandom(map, H, W, 'X');
        
        //if enemy is E
        int eatk = 3;
        int ehp = 10;
        //if enemy is D
        int datk = 2;
        int dhp = 7;

        int enemiesCount = rand() % 3 + 5;

        int* enemiesR = new int[enemiesCount];
        int* enemiesC = new int[enemiesCount];
        int* enemiesHP = new int[enemiesCount];
        int* enemiesATK = new int[enemiesCount];
        bool* enemiesAlive = new bool[enemiesCount];

        for (int i = 0; i < enemiesCount; i++) {
            bool e = (rand() % 2 == 0);
            int r, c;
            randomEmptyCell(map, H, W, &r, &c);
        
            enemiesR[i] = r;
            enemiesC[i] = c;
            enemiesAlive[i] = true;

            if (e) {
                enemiesHP[i] = ehp;
                enemiesATK[i] = eatk;
                map[r][c] = 'E';
            } else {
                enemiesHP[i] = dhp;
                enemiesATK[i] = datk;
                map[r][c] = 'D';
            }
        }

        for (int i = 0; i < H; i++) {
            for (int j = 0; j < W; j++) {
                if (map[i][j] == 'P') {
                    playerRow = i;
                    playerCol = j;
                }
            }
        }
        bool restart = false;

        while (php > 0 && !isQuitGame && !restart) {
            int aliveCount = 0;
            for (int i = 0; i < enemiesCount; i++) {
                if (enemiesAlive[i]) aliveCount++;
            }
            render(map, H, W, playerRow, playerCol, php, patk, BuffHits, moves, inventory, invSize, aliveCount);
            char dir = readInput();
            InputType cintype = classifyInput(dir);

            switch (cintype) {
            case CIN_MOVE: {
                if (movePlayer(map, H, W, &playerRow, &playerCol, dir, inventory, &invSize, &php, patk, &BuffHits, enemiesHP, enemiesATK, enemiesR, enemiesC, enemiesAlive , enemiesCount, &reachedExit))
                    moves++;
                    if (reachedExit) {
                        system("cls");
                        winScreen();
                        char choice;
                        cout<<"RESTART GAME? (Y/N)"<<endl;
                        cin>>choice;
                        if (choice == 'Y' || choice == 'y') {
                            restart = true;
                            break;
                        } else {
                            isQuitGame = true;
                        }
                    }
                if (!reachedExit && !isQuitGame) {
                    moveEnemies(map, H, W, playerRow, playerCol, enemiesR, enemiesC, enemiesHP, enemiesATK, enemiesAlive, enemiesCount, &php, patk, &BuffHits);
                }
                render(map, H, W, playerRow, playerCol, php, patk, BuffHits, moves, inventory, invSize, aliveCount);
                break;
            }
            case CIN_USE_ITEM: {
            char digit = readInput();
            int slot = digit - '1';
            useItem(inventory, &invSize, slot, &php, &BuffHits);
            break;
            }

            case CIN_QUIT: {
                isQuitGame = true;
                break;
            }
        
            default: {
                cout<<"Invalid input!";
                break;
            }
            }
        }
        system("cls");
        if (php <= 0) {
            php = 0;
            endScreen();    
            char choice;
            cout<<"RESTART GAME? (Y/N)"<<endl;
            cin>>choice;

            if (choice == 'N' || choice == 'n') {
                isQuitGame = true;
            }
        }
        if (isQuitGame) {
            playAgain = false;
        }
      
    destroyMap(map, H);

    delete[] enemiesR;
    delete[] enemiesC;
    delete[] enemiesHP;
    delete[] enemiesATK;
    delete[] enemiesAlive;
    }

    return 0;
}
