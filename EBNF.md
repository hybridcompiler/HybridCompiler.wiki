    program = var_stmt | def_block, { var_stmt | def_block } ;
    def_block = "def", def_var, "(", [ def_var, { ",", def_type } ], ")", block ;
    block = "{", { statement }, "}" ;

    statement = var_stmt | expression ;
    var_stmt = def_var, [ "=", expression ] ;
    def_var = type, identifier ;
    type = "var" | "void" ;

    expression = [ identifier, ( "=" | "+=" | "-=" | "*=" | "/=" | "%=" |
                 "<<=" | ">>=" | "&=" | "^=" | "|=" ) ], logical_or ;
    logical_or = logical_and, { "or", logical_and } ;
    logical_and = bitwise_or, { "and", bitwise_or } ;
    bitwise_or = bitwise_xor, { "|", bitwise_xor } ;
    bitwise_xor = bitwise_and, { "^", bitwise_and } ;
    bitwise_and = equality, { "&", equality } ;
    equality = relational, { "==" | "!=", relational } ;
    relational = shift, { "<" | ">" | "<=" | ">=", shift } ;
    shift = additive, { "<<" | ">>", additive } ;
    additive = multiplicative, { "+" | "-", multiplicative } ;
    multiplicative = unary, { "*" | "/" | "%", unary } ;
    unary = [ "+" | "-" | "!" ], factor ;
    factor = integer | identifier | call_function | ( "(", expression, ")" ) ;

    identifier = ( alphabet | "_" ), { alphabet | "_" | integer } ;
    integer = ( digit, { digit } ) |
              ( "0b", binary_number, { binary_number } ) |
              ( "0o", octal_number, { octal_number } ) |
              ( "0x", hex_number, { hex_number } ) ;

    string = '"', { all characters }, '"' ;
    binary_number = "0" | "1" ;
    octal_number = "0" | ... | "7" ;
    hex_number = digit | "a"  | ...  | "f" ;
    digit = "0" | "1" | ... | "9" ;
    alphabet = "A" | ... | "Z" | "a" | ... | "z" ;