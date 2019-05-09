    identifier = ( alphabet | "_" ), { alphabet | "_" | integer } ;
    string = '"', { all characters }, '"' ;
    integer = ( digit, { digit } ) |
              ( "0b", binary_number, { binary_number } ) |
              ( "0o", octal_number, { octal_number } ) |
              ( "0x", hex_number, { hex_number } ) ;
    binary_number = "0" | "1" ;
    octal_number = "0" | ,,, | "7" ;
    hex_number = digit | "a"  | ...  | "f" ;
    digit = "0" | "1" | ... | "9" ;
    alphabet = "A" | ... | "Z" | "a" | ... | "z" ;