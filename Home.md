Welcome to the Litfasssaeule wiki!

Elements of the class 'anzeige'
	public:
		anzeige(int x, int y, int cnt, int l, int c, int d);                                     /* x is width, y is height, l is latch-Pin, c is clock-Pin, d is data-Pin */
		~anzeige();                                                                     /* Destruktor */
		bool isSet(int s);                                                              /* get the State of a Pixel */
		bool setBit(int s, bool state);                                                 /* sets Pixel */
		bool resize(int x, int y);                                                      /* resizes the screen */
		bool clearAll();                                                                /* deletes the screen */
    bool getDataFromTheInternet(char* s, int g, char right, char wrong);            /* gets data from the Internet and converts it to Picture -----> as Chars */
    bool getDataFromTheInternet(char* s, unsigned int g);                           /* gets data from the Internet and converts it to Picture -----> as Chars, but reading the bits */
    bool getDataFromTheInternetHEX(const char* s, unsigned int g);                  /* gets data from the Internet and converts it to Picture -----> as Chars, which ones are in a HEX format */
    bool getDataFromTheInternetHEX(String& s, unsigned int g);                      /* gets data from the Internet and converts it to Picture -----> as String, which one is in an HEX format */
		bool setImage(int x, int y, int w, int h, bool** arr);                          /* Inserts a 2D-Array on the Screen */
		bool set(int x, int y, bool state);                                             /* sets a Pixel */
		bool render(int coulum, int dt = 0);                                            /* Loads the screen to the Array and shown it */
    bool randomize();                                                               /* generates Random Values */
    bool setAll(bool state);                                                        /* sets all Pixels to a Value */
    bool setText(int x, int y, char* s, unsigned int g);                            /* writes Text on the Screen -------> as Char */
    bool setText(int x, int y, const char* s, unsigned int g);                            /* writes Text on the Screen -------> as const Char */
    bool setText(int x, int y, String& s, unsigned int g);                          /* writes Text on the Screen -------> as String */
    bool printMap();                                                                /* prints all Data on the Serial Monitor */
    bool schach();                                                                  /* generates a chess-like screen */
    bool load(int coulum);                                                          /* loads the Pixels into the shift registers ------> horizontal screen */
    bool load(double angle, int l, int cam_pos_x = -1, int cam_pos_y = -1);         /* loads the Pixels into the shift registers ------> vertical screen */
    void apply();                                                                   /* shows the screen */

		int width, height, cnt_arms;
		int _latch, _clock, _data;
		bool** data = NULL;